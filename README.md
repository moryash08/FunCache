# FunCache: Automated Cache Replacement Policy Design with LLMs

## Overview

**FunCache** is a research framework for automating the design and evaluation of cache replacement policies using Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG). The system iteratively generates, compiles, and tests new cache replacement policies for the [ChampSim CRC2](https://crc2.ece.tamu.edu/) simulator, leveraging past results and workload characteristics to guide the search for improved policies.

The project is designed for computer architecture research, especially for exploring new cache replacement strategies in a simulated environment.

## Key Features

- **Automated Policy Generation:** Uses LLMs (via OpenAI API) to generate new C++ cache replacement policies based on top-performing previous policies and workload descriptions.
- **RAG-Driven Prompting:** Retrieves and summarizes the best policies for a given workload to inform the LLM's next suggestion.
- **Automated Compilation & Evaluation:** Compiles generated C++ code, runs it in the ChampSim CRC2 simulator, and parses the results.
- **Experiment Tracking:** Stores all experiments, policies, and results in a local SQLite database (`funsearch.db`).
- **Visualization:** (Optional) Generates plots and statistics for policy performance.
- **Jupyter Notebook Version:** A Jupyter notebook version of the application is provided as `pipeline_final.ipynb` for interactive exploration and experimentation.

## Project Structure

- `run_loop.py` — Main experiment loop: orchestrates prompt generation, code compilation, simulation, and result recording.
- `PromptGenerator.py` — Builds prompts for the LLM using RAG and code templates.
- `RAG.py` — Handles retrieval of top policies and workload descriptions from the experiment database.
- `pipeline_final.ipynb` — Jupyter notebook version of the application for interactive use.
- `ChampSim_CRC2/` — Contains the ChampSim CRC2 simulator, example policies, libraries, and headers.
- `funsearch.db` — SQLite database storing all experiment metadata and results.
- `graphs/` — (Optional) Output directory for generated plots and statistics.

## Requirements

- Python 3.7+
- `openai` Python package
- `python-dotenv`
- GCC (for compiling C++ policies)
- [ChampSim CRC2](https://crc2.ece.tamu.edu/) simulator (included in `ChampSim_CRC2/`)
- OpenAI API key (for LLM access)

## Setup

1. **Clone the repository** and ensure all subfolders (especially `ChampSim_CRC2/`) are present.

2. **Install Python dependencies:**
   ```bash
   pip install openai python-dotenv
   ```

3. **Set up your OpenAI API key:**
   - Create a `.env` file in the project root with the following content:
     ```
     OPENAI_API_KEY=your_openai_api_key_here
     ```

4. **Ensure GCC is installed** and available in your system PATH.

5. **(Optional) Prepare traces** for simulation in `ChampSim_CRC2/trace/`.

## How to Run

The main experiment loop is in `run_loop.py`. It will:

- Retrieve the top-performing policies for a workload.
- Generate a new policy using the LLM.
- Compile and run the new policy in the simulator.
- Record the results in the database.
- Repeat for a set number of iterations.

**To start the experiment loop:**

```bash
python run_loop.py
```

You can adjust parameters (workload, number of iterations, etc.) by editing the configuration section at the top of `run_loop.py`.

**To use the Jupyter notebook version:**

Open `pipeline_final.ipynb` in Jupyter Lab or Jupyter Notebook for an interactive, step-by-step version of the application.

## Adding New Policies

- Place new C++ policy files in `ChampSim_CRC2/example/`.
- The system will automatically compile and test them if referenced in the database.

## Output

- Results and metadata are stored in `funsearch.db`.
- Policy statistics and plots may be generated in the `graphs/` directory.

## References

- [ChampSim CRC2](https://crc2.ece.tamu.edu/)
- [OpenAI API](https://platform.openai.com/docs/api-reference)