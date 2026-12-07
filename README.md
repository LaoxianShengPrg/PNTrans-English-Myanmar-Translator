This English - Myanmar Translator is an open-source translation tool designed for easy sharing and use as a single-file HTML without requiring any API keys.

​Key Features
​Distribution & Architecture: Runs directly in a browser from a single html file(optionally packaged in a ZIP archive) with no backend server or paid API keys required.

​Design & Translation Styles: Separates Spoken (စကားပြော) and Literary (စကားပြေ) styles using rule-based prompts.

​Character Limit & Chunking: Supports up to 15,000 characters and automatically splits longer texts into chunks of roughly 1,200 characters for translation.

​Caching & Unified Output: Stores translated chunks in translationCache as they complete and renders the full result in the output box all at once only after every chunk finishes.

​Endpoint Failover: The main version prioritizes Pollinations AI and falls back to Google GTX / MyMemory if needed.
