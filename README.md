# Pokémon RAG (quick prototype)

A Jupyter notebook that answers questions about Pokémon ("What abilities does Gengar have?",
"What does Eevee evolve into?") with retrieval-augmented generation:

- **Data:** [PokéAPI](https://pokeapi.co/): Pokémon, species, abilities and evolution chains, cached on disk
- **Embeddings:** `all-MiniLM-L6-v2` (runs locally), cosine similarity over per-field chunks in NumPy
- **LLM:** any chat model through [OpenRouter](https://openrouter.ai/)

It also includes a simple stat-based battle simulator and a side-by-side model comparison.

## Requirements

- Python 3.10+
- An OpenRouter API key ([create one here](https://openrouter.ai/keys))

## Setup

```bash
git clone https://github.com/thatAxelGuy/poke-rag.git
cd poke-rag
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install jupyter requests sentence-transformers numpy openai python-dotenv
```

## Provide your API key

The notebook looks for the key in this order:

1. **`OPENROUTER_API_KEY`** from a `.env` file or the environment
2. **macOS Keychain**, under the service name `OPENROUTER_API_KEY`

**`.env` file (any OS):** create `.env` in the project folder with this line, using your own key.
The file is listed in `.gitignore`.

```
OPENROUTER_API_KEY=your-key-here
```

**macOS (Keychain):**

```bash
security add-generic-password -a "$USER" -s OPENROUTER_API_KEY -w
# you'll be prompted to paste the key, so it never lands in your shell history
```

**macOS / Linux (environment variable):**

```bash
read -s OPENROUTER_API_KEY && export OPENROUTER_API_KEY
jupyter lab
```

**Windows (PowerShell):**

```powershell
$env:OPENROUTER_API_KEY = Read-Host "OpenRouter key"
jupyter lab
```

An environment variable must be set in the terminal you start Jupyter from. Never commit your key
or paste it into the notebook.

## Run

1. Open `pokemon_rag.ipynb` and run all cells from the top.
2. The first run downloads data for 151 Pokémon from PokéAPI into `poke_cache/` (a few minutes)
   and the embedding model from Hugging Face. Later runs use the cache.
3. Ask your own questions:

```python
ask("What type is Snorlax and how does it evolve?")
battle("Pikachu", "Onix")
compare("What abilities does Psyduck have?")
```

## Configuration

Change these at the top of the notebook (`COMPARE_MODELS` is in the comparison section):

| Setting | Default | Meaning |
|---|---|---|
| `POKEMON_LIMIT` | `151` | How many Pokémon to load (up to 1025; more = longer first run) |
| `MODEL` | `openai/gpt-4o-mini` | OpenRouter model slug used by `ask()` |
| `TOP_K` | `4` | Documents retrieved per question |
| `COMPARE_MODELS` | Haiku 4.5, GPT-4o-mini | Models used in the comparison section |

## Troubleshooting

- **`RuntimeError: OPENROUTER_API_KEY not found`**: no key was found. Provide it as described above, then restart the kernel (or Jupyter, for an environment variable).
- **"You are sending unauthenticated requests to the HF Hub"**: harmless. Optionally set `HF_TOKEN` for faster downloads.
- **Model errors (403/404) from OpenRouter**: the slug may be wrong or blocked for your key. Check [openrouter.ai/models](https://openrouter.ai/models).

## Data

Pokémon data comes from [PokéAPI](https://pokeapi.co/). Please respect its
[fair-use policy](https://pokeapi.co/docs/v2#fairuse): the notebook caches every response, so each resource is fetched only once.
Pokémon and Pokémon character names are trademarks of Nintendo.

## License

The code is released under the [MIT License](LICENSE). It doesn't cover Pokémon names, characters or PokéAPI data.
