# 1. Script Overview and Purpose:

The script, `keywords4cv_0.24.py`, implements a sophisticated keyword extraction and analysis pipeline tailored for job descriptions. It aims to mimic and extend the functionality of an Applicant Tracking System (ATS) by identifying, scoring, and categorizing keywords within a corpus of job descriptions, comparing them against a user-defined set of skills and categories. The script goes beyond simple keyword matching by incorporating techniques like fuzzy matching, semantic similarity analysis, and reinforcement learning for adaptive parameter tuning.

# 2. Data Input Stage:

*   **2.1. Source:**
    *   **Primary Input (Job Descriptions):** The `-i` or `--input` command-line argument *must* resolve to a valid, readable file path accessible by the script's execution environment. This path is treated as a string and passed directly to the `open()` function. Potential failure points include:
        *   **Permissions:** The script's user must have read permissions on the file.
        *   **File Existence:** The file must exist at the specified path.
        *   **Path Validity:** The path must be correctly formatted for the operating system.
    *   **Secondary Input (Configuration):** The `-c` or `--config` argument behaves similarly to the input argument, requiring a valid, readable file path. The same potential failure points apply. The configuration file *must* be a valid YAML file adhering to a specific schema, validated rigorously by both `schema` and `pydantic`.
    *   **Tertiary Input (Synonyms):** The `phrase_synonyms_path` within `config.yaml` is *optional*. If provided, it *must* be a valid, readable file path, subject to the same constraints as the primary input.  If `phrase_synonym_source` is set to `api`, the `api_endpoint` *must* be a valid URL, and the `api_key` *must* be a valid string (although its correctness is only verified during the API call).
    * **Environment Variable:** The `K4CV_CACHE_SALT` environment variable is checked. If it exists, its value is used; otherwise, the `cache_salt` value from the config file is used. If neither is present, a default value (`default_secret_salt`) is used.

*   **2.2. Data Format:**
    *   **Job Descriptions (JSON):** The JSON structure is strictly enforced. Deviations (e.g., incorrect nesting, invalid data types, missing keys) will result in a `json.JSONDecodeError`. The script expects a *single* top-level dictionary; other JSON structures (e.g., a list of dictionaries) will be misinterpreted. The values (job descriptions) are expected to be strings, but no explicit length limit is enforced *at this stage* (length limits are applied during sanitization).
    *   **Configuration (YAML):** The YAML structure is validated against a complex schema defined in `config_validation.py`. This schema enforces data types, allowed values, and relationships between different configuration parameters.  The `schema` library provides initial structural validation, while `pydantic` provides more fine-grained validation and type coercion.  The `Config` class and nested models (e.g., `ValidationConfig`, `TextProcessingConfig`, etc.) define the expected structure and data types. The `extra="forbid"` setting in the `Config` class ensures that no undefined parameters are allowed in the configuration file.
    *   **Synonyms (JSON):** Similar to job descriptions, the JSON structure is strictly enforced. The top level *must* be a dictionary. Keys *must* be strings, and values *must* be lists of strings. Empty lists are permitted, but `null` values or other data types within the lists will cause errors during processing.
    * **Synonyms (API):** The API response *must* be valid JSON. The script specifically checks for the presence of the `synonyms` key. The value associated with this key *must* be a list of strings. Any deviation from this format will result in a warning, and the API synonyms will be ignored for that particular phrase.  The script implements a retry mechanism with exponential backoff for API calls, handling `requests.Timeout` and `requests.RequestException` errors.

*   **2.3. Data Loading/Ingestion:**
    *   **Job Descriptions:** The `load_job_data` function uses a `try...except` block to handle potential errors. The `with open(...)` statement ensures proper file handling (automatic closing). The `encoding="utf-8"` argument explicitly specifies UTF-8 encoding, which is crucial for handling a wide range of characters. The `json.load(f)` function directly parses the file's contents into a Python dictionary.
    *   **Configuration:** The `load_config` function also uses a `try...except` block. It reads the entire YAML file into memory using `f.read()`, then parses it with `yaml.safe_load()`. `yaml.safe_load()` is used instead of `yaml.load()` for security reasons, preventing arbitrary code execution from malicious YAML files. The Pydantic validation occurs *after* the initial YAML parsing.
    *   **Synonyms:** If `phrase_synonym_source` is `static`, the `_load_phrase_synonyms` function uses a `try...except` block and `with open(...)` for file handling, similar to `load_job_data`.  If the source is `api`, the `_get_synonyms_from_api` method uses the `requests.get()` function with a `timeout` parameter to prevent indefinite hanging. It includes detailed error handling for various API failure scenarios, including timeouts, connection errors, and invalid JSON responses.  The API response is cached in `self.api_cache` to reduce the number of API calls.
    * **NLTK Resources:** The `ensure_nltk_resources` function uses `nltk.data.find` to check if a resource exists. If not, it calls `nltk.download` with `quiet=True` to suppress download output.

*   **2.4. Libraries/Modules Used (Input Stage):**
    *   `json`: Specifically, the `load` function for reading and parsing JSON data.
    *   `yaml`: The `safe_load` function is used, avoiding the potentially unsafe `load` function.
    *   `argparse`: The `ArgumentParser` and related classes are used to define and parse command-line arguments.
    *   `sys`: Used for `sys.exit` to terminate the script on errors and `sys.version_info` to check the Python version.
    *   `pathlib`: The `Path` class is used for creating and manipulating file paths in an OS-independent manner.
    *   `pydantic`: The `BaseModel`, `Field`, `ValidationError`, and `field_validator` components are used extensively for defining the configuration schema and validating the loaded configuration.
    *   `nltk`: Used for downloading and finding NLTK resources, specifically `nltk.data.find` and `nltk.download`.
    *   `requests`: The `get` function is used to make HTTP requests to the synonym API, along with exception handling for `Timeout` and `RequestException`.
    * `os`: Used with `os.environ.get` to retrieve environment variables.

**3. Data Processing Pipeline (Step-by-Step):**

*   **Step 1: Initialization and Configuration Loading**

    *   **3.1.1. Input Data for this Step:** Command-line arguments (strings) provided by the operating system.
    *   **3.1.2. Operations Performed:**
        *   `argparse.ArgumentParser.parse_args()`: Parses the command-line strings, converting them into Python data types (strings for file paths).  This step handles default values and argument validation (e.g., checking if the arguments are provided).
        *   `initialize_analyzer(args.config)`:
            *   `load_config(config_path)`:
                *   `Path(config_path)`: Converts the string path to a `Path` object.
                *   `with open(...)`: Opens the file in read mode (`"r"`) with UTF-8 encoding (`encoding="utf-8"`).
                *   `yaml.safe_load(f)`: Parses the YAML content into a Python dictionary.
                *   `Config(**raw_config)`: Creates a Pydantic `Config` object, triggering validation against the defined schema. This step performs type coercion (e.g., converting strings to integers or floats where appropriate) and checks for constraints (e.g., minimum/maximum values, allowed values).
                *   `config.dict(by_alias=True)`: Converts the Pydantic object to a dictionary, using aliases for field names (e.g., `format_` becomes `format`).
            *   `ensure_nltk_resources()`:  Iterates through a predefined list of NLTK resources (`NLTK_RESOURCES`). For each resource:
                *   `nltk.data.find(resource)`: Attempts to locate the resource.
                *   `nltk.download(resource.split("/")[1], quiet=True)`: If the resource is not found, it's downloaded.
            *   `OptimizedATS(config_path)`:  The constructor of the `OptimizedATS` class performs extensive initialization:
                *   `self.config = load_config(config_path)`: Stores the validated configuration.
                *   `self._load_and_configure_spacy_model()`:
                    *   Retrieves the `spacy_model` name from the configuration.
                    *   Determines the enabled and disabled spaCy pipeline components based on the configuration.
                    *   `spacy.load(model_name, disable=disabled)`: Attempts to load the specified spaCy model, disabling the specified components.
                    *   Adds `sentencizer` and `lemmatizer` if they are not already in the pipeline and are required.
                    *   Implements a retry mechanism with exponential backoff for loading the model, handling `OSError` exceptions.  If loading fails, attempts to download the model using `spacy.cli.download(model_name)`.
                *   `AdvancedKeywordExtractor(self.config, self.nlp)`: Initializes the keyword extractor:
                    *   `self._load_phrase_synonyms()`: Loads phrase synonyms, either from a file (if `phrase_synonym_source` is "static") or from an API (if `phrase_synonym_source` is "api").  This function includes validation of the synonym data using the `SynonymEntry` Pydantic model.
                    *   `self._load_and_process_all_skills()`: Loads, preprocesses, and expands all skills from the `keyword_categories` in the configuration. This involves preprocessing (lowercasing, cleaning), tokenization, n-gram generation, and synonym generation (including both static/API synonyms and WordNet-based synonyms).
                    *   Initializes `self.category_vectors`, `self.ngram_range`, and other attributes.
                *   `ParallelProcessor(self.config, self.nlp, self.keyword_extractor)`: Initializes the parallel processor.
                *   `TrigramOptimizer(...)`: Initializes the trigram optimizer:
                    *   Creates an `LRUCache` for caching trigram candidates.
                    *   Warms up the cache with a subset of the skills from the `keyword_categories`.
                *   `SmartChunker(self.config)`: Initializes the smart chunker.
                *   `AutoTuner(self.config)`: Initializes the auto tuner.
                *   `self.working_dir = Path(...)`: Creates a `Path` object for the working directory.
                *   `self.working_dir.mkdir(exist_ok=True)`: Creates the working directory if it doesn't exist.
                *   `self.run_id = ...`: Generates a unique run ID using `xxhash` and the current time.
                *   `self._validate_config()`: Performs final configuration validation using Pydantic.
                *   `self._add_entity_ruler(self.nlp)`: Adds an entity ruler to the spaCy pipeline:
                    *   Creates patterns for section headings and skills based on the configuration.
                    *   Adds these patterns to the entity ruler.
                *   `self._init_categories()`: Calculates and stores centroid vectors for each keyword category.
        *   `load_job_data(args.input)`:
            *   `with open(input_file, "r", encoding="utf-8") as f`: Opens the job description file.
            *   `return json.load(f)`: Loads and parses the JSON data.
    *   **3.1.3. Output Data of this Step:**
        *   `analyzer`: A fully initialized `OptimizedATS` instance.  This object contains:
            *   `config`: The validated configuration (as a dictionary).
            *   `nlp`: The loaded and configured spaCy model.
            *   `keyword_extractor`: An initialized `AdvancedKeywordExtractor` instance.
            *   `processor`: An initialized `ParallelProcessor` instance.
            *   `trigram_optim`: An initialized `TrigramOptimizer` instance.
            *   `chunker`: An initialized `SmartChunker` instance.
            *   `tuner`: An initialized `AutoTuner` instance.
            *   `working_dir`: A `Path` object representing the working directory.
            *   `run_id`: A unique string identifier for the current run.
        *   `jobs`: A Python dictionary containing the job descriptions, loaded from the input JSON file.
    *   **3.1.4. Storage of Intermediate Results:** All initialized objects and data are stored in memory as attributes of the `analyzer` object or as local variables within the `run_analysis` function.
    *   **3.1.5. Libraries/Modules Used (Step 1):**  The same as listed in the previous response, with more specific function calls detailed above.
    *   **3.1.6. Computational Complexity:**
        *   **Argument Parsing:** O(1).
        *   **Configuration Loading:** I/O bound (reading the file). YAML parsing complexity depends on the size and complexity of the YAML file, but it's generally efficient. Pydantic validation adds some overhead, but it's also relatively fast.
        *   **NLTK Resource Download:** I/O bound (downloading files). This only happens if the resources are not already present.
        *   **spaCy Model Loading:** This is the most computationally expensive part of this step. The complexity depends on the size of the spaCy model and the number of components in the pipeline. Loading a large model like `en_core_web_lg` can take several seconds.
        *   **Keyword Extractor Initialization:** Loading synonyms and pre-processing skills can take some time, depending on the size of the synonym file and the number of skills.
        *   **Other Initializations:** The remaining initialization steps (creating the parallel processor, trigram optimizer, etc.) are relatively fast.

*   **Step 2: Job Description Sanitization**

    *   **3.2.1. Input Data for this Step:** The `jobs` dictionary: `{job_title (str): job_description (str)}`.
    *   **3.2.2. Operations Performed:**
        *   `analyzer.sanitize_input(jobs)`:
            *   Creates an empty dictionary `cleaned = {}`.
            *   Iterates through the `jobs` dictionary using `jobs.items()`.
            *   **Title Check:** `isinstance(title, str)`: Checks if the title is a string.
                *   If False:
                    *   `self.config["validation"].get("allow_numeric_titles", False)`: Checks the configuration.
                    *   If `allow_numeric_titles` is True: `title = str(title)`: Converts the title to a string.
                    *   If `allow_numeric_titles` is False: Logs a warning and continues to the next iteration (skipping the current job).
                *   If True: Proceeds to the description check.
            *   **Description Check:** `isinstance(desc, str) and desc.strip()`: Checks if the description is a string and is not empty after stripping whitespace.
                *   If False:
                    *   `self.config["validation"].get("empty_description_policy", "warn")`: Checks the configuration.
                    *   If `empty_description_policy` is "error": Logs an error and continues to the next iteration.
                    *   If `empty_description_policy` is "warn": Logs a warning.
                    *   If `empty_description_policy` is "allow": Proceeds without logging.
                *   If True: `cleaned[title] = desc.strip()`: Adds the job title and stripped description to the `cleaned` dictionary.
            *   Returns the `cleaned` dictionary.
        * The config also has a `strict_mode` option. If this is set to `True`, the script will raise an exception instead of logging a warning or error.
    *   **3.2.3. Output Data of this Step:** `cleaned`: A dictionary with the same structure as `jobs`, but potentially containing fewer entries (if any jobs were discarded due to invalid titles or descriptions).
    *   **3.2.4. Storage of Intermediate Results:** The `cleaned` dictionary replaces the original `jobs` dictionary in memory.
    *   **3.2.5. Libraries/Modules Used (Step 2):** `logging`.
    *   **3.2.6. Computational Complexity:** O(n), where n is the number of job descriptions in the input `jobs` dictionary. The operations within the loop (type checking, string stripping) are constant time.

*   **Step 3: Dataset Statistics Calculation**

    *   **3.3.1. Input Data for this Step:** The `cleaned` dictionary: `{job_title (str): job_description (str)}`.
    *   **3.3.2. Operations Performed:**
        *   `analyzer._calc_dataset_stats(job_descriptions)`:
            *   `lengths = [len(desc) for desc in job_descriptions.values()]`: Creates a list of the lengths of all job descriptions.
            *   `"avg_length": np.mean(lengths) if lengths else 0`: Calculates the average length using `np.mean()`. Handles the case where the list is empty to avoid a `ZeroDivisionError`.
            *   `"num_texts": len(job_descriptions)`: Gets the number of job descriptions.
            *   Returns a dictionary: `{"avg_length": ..., "num_texts": ...}`.
    *   **3.3.3. Output Data of this Step:** `dataset_stats`: A dictionary containing the calculated statistics.
    *   **3.3.4. Storage of Intermediate Results:** The `dataset_stats` dictionary is stored in memory.
    *   **3.3.5. Libraries/Modules Used (Step 3):** `numpy` (specifically, the `mean` function).
    *   **3.3.6. Computational Complexity:** O(n), where n is the number of job descriptions. Calculating the length of each description and then the mean is linear in the number of descriptions.

*   **Step 4: Chunk Size Determination**

    *   **3.4.1. Input Data for this Step:** The `dataset_stats` dictionary: `{"avg_length": ..., "num_texts": ...}`.
    *   **3.4.2. Operations Performed:**
        *   `analyzer.chunker.get_chunk_size(dataset_stats)`:
            *   `state = (...)`: Creates a tuple representing the current state, based on `avg_length`, `num_texts`, and current memory usage (`psutil.virtual_memory().percent`). The state is discretized into bins (e.g., `avg_length` divided by 100).
            *   `self.state_history.append(state)`: Appends the current state to a deque (`state_history`).
            *   Iterates through the keys of the Q-table (`self.q_table`), decaying the Q-values by `self.decay_factor` and removing entries with very small values (less than 0.01).
            *   `self.q_table.get(state, self.config["dataset"]["default_chunk_size"])`: Retrieves the Q-value for the current state. If the state is not in the Q-table, uses a default chunk size from the configuration.
            *   `max(...)`, `min(...)`: Clamps the calculated chunk size between `min_chunk_size` and `max_chunk_size` (from the configuration).
            *   Returns the calculated chunk size.
    *   **3.4.3. Output Data of this Step:** An integer representing the chunk size.
    *   **3.4.4. Storage of Intermediate Results:** The Q-table (`self.q_table`) and state history (`self.state_history`) are stored as attributes of the `SmartChunker` object.
    *   **3.4.5. Libraries/Modules Used (Step 4):** `cachetools` (for `LRUCache`), `psutil`, `collections` (for `defaultdict` and `deque`), `numpy`.
    *   **3.4.6. Computational Complexity:**
        *   Q-table lookup: O(1) on average (due to the use of `LRUCache`).
        *   Q-table decay and cleanup: The complexity depends on the size of the Q-table, but it's amortized over multiple calls.
        *   Other operations (creating the state tuple, clamping the chunk size): O(1).

*   **Step 5: Job Description Chunking**

    *   **3.5.1. Input Data for this Step:**
        *   The `cleaned` dictionary: `{job_title (str): job_description (str)}`.
        *   The calculated chunk size (integer).
    *   **3.5.2. Operations Performed:**
        *   `analyzer._create_chunks(job_descriptions)`:
            *   `items = list(job_descriptions.items())`: Converts the dictionary into a list of (key, value) pairs.
            *   Uses a list comprehension with slicing to create chunks: `[dict(items[i : i + chunk_size]) for i in range(0, len(job_descriptions), chunk_size)]`.
            *   Returns the list of chunks.
    *   **3.5.3. Output Data of this Step:** A list of dictionaries, where each dictionary is a chunk of job descriptions.
    *   **3.5.4. Storage of Intermediate Results:** The list of chunks is stored in memory.
    *   **3.5.5. Libraries/Modules Used (Step 5):** None.
    *   **3.5.6. Computational Complexity:** O(n), where n is the number of job descriptions. Converting the dictionary to a list and creating the chunks is linear in the number of descriptions.

*   **Step 6: Keyword Extraction (per chunk)**

    *   **3.6.1. Input Data for this Step:** A single chunk of job descriptions (a dictionary: `{job_title (str): job_description (str)}`).
    *   **3.6.2. Operations Performed:**
        *   Iterates through the chunks (outer loop in `analyze_jobs`).
        *   `texts = list(chunk.values())`: Extracts the job description texts into a list.
        *   `enhanced_keywords_with_original = list(self.processor.keyword_extractor.extract_keywords(texts))`: Calls the keyword extraction function and immediately converts the generator output to a list.
        *   `self.processor.keyword_extractor.extract_keywords(texts)`:
            *   `workers = self.get_optimal_workers(texts)`: Determines the optimal number of worker processes for parallel processing, based on system resources and text complexity. This involves sampling texts, calculating their complexity (length + number of entities), and considering available memory.
            *   `chunk_size = max(1, len(texts) // workers)`: calculates chunk size for the `nlp.pipe`
            *   `chunks = self._chunk_texts(texts, chunk_size)`: creates chunks of texts for the nlp.pipe
            * `with ProcessPoolExecutor(max_workers=workers) as executor:`: Creates a process pool for parallel processing.
            * `results = list(executor.map(self._process_text_chunk, chunks))`: uses `executor.map` to process chunks by multiple processes.
            * Inside `_process_text_chunk`:
                *   `docs = list(self.nlp.pipe(texts))`: Processes the texts in batches using `nlp.pipe`. This is where spaCy performs tokenization, POS tagging, lemmatization, and entity recognition. The `batch_size` and `n_process` parameters control the batching and parallel processing within spaCy.
                *   Iterates through the `docs` and corresponding `texts` using `zip(docs, texts)`.
                *   **Entity Extraction:** `entity_keywords = [ent.text for ent in doc.ents if ent.label_ == "SKILL"]`: Extracts entities labeled as "SKILL".
                *   **Tokenization and Lemmatization:**
                    *   Identifies the spans of skill entities.
                    *   Iterates through tokens in the `doc`.
                    *   For tokens *not* within skill entity spans:
                        *   Checks if the token's length is greater than 1 and if it's not a stop word.
                        *   If both conditions are true, appends the lowercase lemma of the token to `non_entity_tokens`.
                    *   `preprocessed_text = self.preprocessor.preprocess(" ".join(non_entity_tokens))`: Preprocesses the non-entity tokens (lowercasing, removing URLs, emails, special characters, and extra whitespace).
                    *   `token_list = preprocessed_text.split()`: Splits the preprocessed text into a list of tokens.
                *   **N-gram Generation:**
                    *   `for n in range(self.ngram_range[0], self.ngram_range[1] + 1):`: Iterates through the specified n-gram range.
                    *   `non_entity_keywords.update(self._generate_ngrams(token_list, n))`: Generates n-grams using the `_generate_ngrams` function (which also filters stop words and short tokens) and adds them to the `non_entity_keywords` set.
                *   **Keyword Filtering:**
                    *   Combines `entity_keywords` and `non_entity_keywords` into a single set `keywords`.
                    *   Filters `keywords` to remove short keywords (length <= 1) and keywords consisting entirely of stop words.
                * **Fuzzy Matching and POS Filtering:**
                    * `_apply_fuzzy_matching_and_pos_filter`:
                        * Iterates through the `filtered_keywords`.
                        * If a keyword is already in `self.all_skills` (lowercase), it's added to the `filtered_keywords` list directly.
                        * Otherwise, uses `rapidfuzz.process.extractOne` to find the best match in `self.all_skills`.
                        * If a match is found with a score above the `score_cutoff`, and if the matched term's POS tag is in the `allowed_pos` list, the *matched term* (from `all_skills`) is added to `filtered_keywords`.
                *   **Semantic Filtering:**
                    *   `_semantic_filter`:
                        *   Checks if `semantic_validation` is enabled in the configuration.
                        *   Removes keywords that are in the `negative_keywords` list.
                        *   Calls `_is_in_context` for each keyword:
                            *   Calculates the embedding of the keyword using spaCy.
                            *   Extracts a context window around the keyword in the original text, using `_extract_sentences` and `_get_context_window`. These functions handle sentence splitting (including bullet points and numbered lists) and paragraph breaks.
                            *   Calculates the embedding of the context window.
                            *   Calculates the cosine similarity between the keyword embedding and the context window embedding.
                            *   Returns `True` if the similarity is above the `similarity_threshold`, `False` otherwise.
                *   Yields the `(original_tokens, filtered_keywords)` tuple.
    *   **3.6.3. Output Data of this Step:** For each chunk, a list of tuples is produced. Each tuple has the form `(original_tokens, filtered_keywords)`, where:
        *   `original_tokens`: A list of *all* identified tokens (including entities) in the job description, converted to lowercase.
        *   `filtered_keywords`: A list of keywords that have passed all filtering steps (n-gram generation, fuzzy matching, semantic validation, stop word removal, length checks).
    *   **3.6.4. Storage of Intermediate Results:**
        *   spaCy `Doc` objects are processed in batches, and their intermediate results (tokens, POS tags, lemmas, embeddings) are stored within the `Doc` objects themselves. These objects are released after each batch is processed.
        *   The `original_tokens` and `filtered_keywords` lists are stored in memory for each job description.
        * The `all_skills` set is stored in memory.
    *   **3.6.5. Libraries/Modules Used (Step 6):** `spacy`, `rapidfuzz`, `sklearn.feature_extraction.text` (for `TfidfVectorizer`, although it's not directly used in this step, it's part of the overall process), `numpy`, `concurrent.futures` (for `ProcessPoolExecutor`), `logging`, `re`.
    *   **3.6.6. Computational Complexity:** This is the most computationally intensive step in the pipeline.
        *   **spaCy Processing (`nlp.pipe`):** The complexity of spaCy processing depends on the length of the text, the complexity of the pipeline (number of components), and the size of the vocabulary.  For the `en_core_web_lg` model, processing a single sentence can take milliseconds to tens of milliseconds, depending on the sentence's length and complexity.  Batch processing with `nlp.pipe` significantly improves efficiency.
        *   **N-gram Generation (`_generate_ngrams`):** The number of n-grams grows rapidly with the length of the text and the `ngram_range`.  For a text of length *n* and an n-gram range of (1, 3), the number of n-grams is O(n) for unigrams, O(n) for bigrams, and O(n) for trigrams. The filtering within `_generate_ngrams` (stop words, short tokens) reduces the number of n-grams.
        *   **Fuzzy Matching (`rapidfuzz.process.extractOne`):** The complexity of fuzzy matching depends on the algorithm used and the size of the vocabulary (`self.all_skills`). `rapidfuzz` is highly optimized, but for a large `all_skills` set, this can still be a significant cost. The `extractOne` function finds the *best* match, which is generally faster than finding all matches above a threshold.
        *   **Semantic Validation (`_is_in_context`):**
            *   **Embedding Calculation:** Calculating the embedding for the keyword and the context window involves matrix operations within spaCy. The complexity depends on the embedding dimension (which is fixed for a given spaCy model) and the length of the text being embedded.
            *   **Cosine Similarity:** Calculating the cosine similarity between two vectors is O(d), where d is the embedding dimension.
        *   **Parallel Processing (`ProcessPoolExecutor`):** The use of `ProcessPoolExecutor` distributes the work across multiple CPU cores, reducing the overall processing time.  The speedup depends on the number of cores, the overhead of process creation and communication, and the workload distribution.
        * **Overall:** The complexity of this step is difficult to express with a single Big O notation due to the combination of different operations and the use of parallel processing. However, it's clear that this step is computationally intensive, and its performance is heavily influenced by the length of the job descriptions, the size of the `all_skills` set, the `ngram_range`, the `similarity_threshold`, and the efficiency of the spaCy model and `rapidfuzz`.

*   **Step 7: Keyword Scoring and Aggregation (per chunk)**

    *   **3.7.1. Input Data for this Step:**
        *   `keywords`: A dictionary mapping job titles to tuples of `(original_tokens, filtered_keywords)`.
        *   `chunk`: The original chunk of job descriptions (a dictionary).
    *   **3.7.2. Operations Performed:**
        *   `analyzer._process_chunk(keywords, chunk)`:
            *   `dtm, features = self._create_tfidf_matrix(list(keywords.values()))`:
                *   Checks if `self.tfidf_vectorizer` has already been initialized.
                *   If not initialized:
                    *   If the total number of keywords is greater than 100,000, samples 100,000 keywords randomly.
                    *   Creates a `TfidfVectorizer` object, configuring it with:
                        *   `ngram_range`: From the configuration.
                        *   `max_features`: From the configuration.
                        *   `dtype`: `np.float32`.
                        *   `lowercase`: `False`.
                        *   `tokenizer`: A lambda function that simply returns the input (since the keywords are already tokenized).
                        *   `preprocessor`: A lambda function that simply returns the input.
                    *   `self.tfidf_vectorizer.fit(all_keywords)`: Fits the vectorizer on the (potentially sampled) keywords. This builds the vocabulary.
                *   `dtm = self.tfidf_vectorizer.transform(combined_sets)`: Transforms the keyword sets for the current chunk into a TF-IDF matrix. This uses the vocabulary built during the `fit` step.
                * Returns the Document-Term Matrix (`dtm`) and the feature names (`features`).
            *   `results = list(self._calculate_scores(dtm, features, keywords, chunk))`: Calls the `_calculate_scores` function and immediately converts the generator output to a list.
            *   `self._calculate_scores(...)`:
                *   `dtm_coo = dtm.tocoo()`: Converts the TF-IDF matrix to a COOrdinate format, which is efficient for iterating through non-zero elements.
                *   `job_descriptions_list = list(job_descriptions.items())`: Converts the job descriptions dictionary to a list of (title, description) pairs.
                *   Iterates through the non-zero elements of the TF-IDF matrix using `zip(dtm_coo.row, dtm_coo.col, dtm_coo.data)`.
                *   For each non-zero element:
                    *   `job_index = row`, `term_index = col`, `value = data`: Gets the row (job index), column (term index), and value (TF-IDF score) from the matrix.
                    *   Retrieves the job title and term using the indices.
                    *   Gets `original_tokens` and `expanded_keywords` from the `keyword_sets` using the `job_index`.
                    *   `presence = 1 if isinstance(original_tokens, list) and term in original_tokens else 0`: Calculates the frequency (presence/absence) of the term in the *original* tokens.
                    *   `score = ...`: Calculates the final score:
                        *   `weighting.get("tfidf_weight", 0.7) * value`: TF-IDF component.
                        *   `+ weighting.get("frequency_weight", 0.3) * presence`: Frequency component.
                    *   `if term_lower in self.keyword_extractor.all_skills`: Checks if the lowercase term is 