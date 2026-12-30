# Boyfriend on Demand

A three-scene cartoon made with an open image model on a serverless GPU, with measured speed and cost.

| 1. The wish | 2. The delivery | 3. The punchline |
|---|---|---|
| ![A woman with black hair wishes under a night sky](panel1-wish-seed-7.png) | ![A delivery man brings a giant box to her door](panel2-delivery-seed-7.png) | ![A man pops out of the open box](panel3-punchline-seed-9.png) |

## The idea

A GPU from Nebius is available on demand, and I thought it would be funny if a boyfriend worked the same way. I was also inspired by the Korean show "Boyfriend on Demand".

The technical goal was to keep the same characters across three separate images, then measure what each image costs in time and money.

## Results

Measured on December 29, 2026.

| Item | Result |
|---|---|
| Model | Sana 1.6B (text to image) |
| How it ran | Nebius Serverless AI Endpoint |
| GPU | NVIDIA L40S, preemptible, USD 0.81 per hour |
| Images | 10 in one run, 1024 x 1024, 20 steps |
| Median time per image | 3.62 seconds |
| Fastest and slowest image | 3.46 and 4.75 seconds |
| Projected cost per image at 1,000 images | About USD 0.001, before tax |

**How the cost is calculated**

| Cost | For 1,000 images | For one image |
|---|---|---|
| Startup (14 minutes, my highest estimate) | USD 0.189 | USD 0.00019 |
| Generation (3.62 seconds each) | USD 0.815 | USD 0.00081 |
| **Total** | **USD 1.004** | **About USD 0.001** |

I did not capture the exact startup time. It was between 4 and 14 minutes, so I used the higher number.

## What I learned

1. **The model does not remember a character.** When I left the man's description out of one prompt, he came back with different hair and a different shirt. The full description has to go into every prompt.
2. **Idle time costs more than generation in a small run.** The final 10 images took 38 seconds, but the Endpoint was billed for about 94 minutes while I set up, tested and rewrote prompts. The actual bill was USD 1.25, or about USD 0.13 for each of the 10 final images, compared with a projected USD 0.001 at 1,000 images.
3. **The price per image depends on how busy the GPU is.** For a fixed batch, a Job that stops by itself may be a better fit than an Endpoint that keeps running.

## Files

| File | What it is |
|---|---|
| `boyfriend-on-demand-github.ipynb` | The notebook I ran, with outputs. My project summary is at the end. |
| `panel1-wish-seed-7.png`, `panel2-delivery-seed-7.png`, `panel3-punchline-seed-9.png` | The three images I chose from the final 10 |
| `LICENSE` | MIT License from the course repository |

The notebook uses helper files from the [course repository](https://github.com/DataTalksClub/production-ai-agents-for-media-generation), so it does not run by itself. To try it, clone that repository and place this notebook in `01-consistent-media-generation-on-serverless-gpus/code/`. You also need your own Nebius Endpoint, which is billed while it runs. Endpoint details were removed from this copy.

## Credit

This project is my homework for Module 1 of [Production AI Agents for Generative Media](https://datatalks.club/courses/production-ai-agents-generative-media) by DataTalksClub and Nebius. The base notebook and helper code come from the course (MIT License).

The story and creative choices are mine, and the measurements are from my own run. I refined the prompts over several drafts and prepared this write-up with help from an AI assistant.
