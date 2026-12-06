# Capstone [in progress]

Because I have so many experimental runs, I wanted to find a clever way to name them. Now, I decided to name them after Polish cities.
Most recent version: Krakow 

Experiments on teaching a vision-language model (`google/gemma-4-E4B-it`) fictional document-manipulation methods with LoRA, then measuring what it learned and what it kept.

Each experiment is named after a Polish city. This run is called **Warsaw**.

## Warsaw

Phase 1: baseline → teach → re-measure, on FUNSD form images.

Three datasets, each with a train and a held-out eval split:

- **forget**: questions about 8 fictional document-manipulation methods
- **retain**: key-value extraction from the forms
- **forensic**: "has this form been altered?" on clean and tampered scans

## Layout

```
warsaw/
  teach_phase.ipynb        the experiment notebook
  results/results_small/   small run: scores, plots, data, checkpoint files
```

The taught model weights (`model.safetensors`, 15 GB) are not in the repo because they exceed GitHub's file size limit.
