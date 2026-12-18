# SATP Death Counts

Code, results and paper for "From Narratives to Numbers: Evaluating Automated Fatality Count Extraction for Conflict Event Data" (Teitelbaum, working paper presented at the APSA Virtual Research Meeting, April 2026). It compares fine-tuned sequence-to-sequence models and prompted LLMs at counting the deaths in reports of incidents in India's Maoist insurgency, from the South Asia Terrorism Portal (SATP).

## Origin

This repository was split from [code-satp](https://github.com/gw-code-satp/code-satp) on 14 December 2026 (main branch, commit `b6611e6c`), with `git filter-repo`, so the history of these folders is kept. Issue numbers in older commit messages refer to `code-satp`'s issues.

| Here | From `code-satp` |
|---|---|
| `papers/death-counts/` | `papers/death-counts/` |
| `models/count-models/` | `models/count-models/` |
| `data/` | the two `data/` files the models read (see `data/SOURCE.md`) |
| `presentations/` | `presentations/death-counts-apsa/`, `extraction-models-pssi/` and `gw-coders-presi/` (the APSA, PSSI and GW Coders talks) |

## Layout

```
papers/death-counts/   Quarto manuscript, figures and results
models/count-models/   seq2seq and LLM notebooks, the validation and test splits (data/), and modal_llm_repro.py,
                       which reproduces the paper's raw-text Llama-3.1-8B runs on Modal
data/                  frozen SATP coded data (see SOURCE.md)
presentations/         slides for the APSA, PSSI and GW Coders talks (Quarto revealjs; the HTML opens as is)
```

The notebooks are the Colab notebooks behind the paper's results and are kept as they were. Some still clone `code-satp` and read its data, which matches the files in `data/`.

## License

- **Code** is released under the [MIT License](LICENSE).
- **Our codings and model outputs** are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Incident reports** come from the [South Asia Terrorism Portal](https://www.satp.org). See SATP's [terms of use](https://www.satp.org/disclaimer).
