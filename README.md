# Darb AI Assistant

## Project Overview

This project is my final capstone for the AE-203 course. Darb AI Assistant is a bilingual customer support assistant for a fictional transit service. It helps users ask about fares, student discounts, refund policies, trip status, and complaint tickets using synthetic data.

## Features

- Arabic and English questions and answers.
- Retrieval-Augmented Generation (RAG) for policy questions.
- Policy references in generated answers.
- Structured complaint information using Pydantic.
- Trip status lookup and preliminary refund eligibility checks.
- Complaint ticket creation after explicit user confirmation.
- Basic protection against prompt injection and unsupported requests.
- A Gradio chat interface.

## Technologies Used

- Python and Google Colab
- Groq API and LangChain
- ChromaDB and Hugging Face embeddings
- Pydantic
- Pandas
- Gradio

## Workflow

The assistant retrieves relevant policy documents and uses a language model to generate answers. For specific trip requests, it can use tools to check trip status and apply Python refund rules. Complaint tickets require user confirmation before submission.

## Setup and Run Instructions

1. Open `Darb_Fares_Refunds_Capstone.ipynb` in Google Colab.
2. Upload the course-provided `darb.py` file to the Colab session (`/content/darb.py`).
3. Add your Groq API key to Colab Secrets with the name `GROQ_API_KEY` and enable notebook access.
4. Run the setup and remaining notebook cells in order. If dependency installation requires a session restart, restart and rerun the required setup cells.
5. Run the evaluation cells to reproduce the results, subject to API availability and rate limits.
6. Optionally, run the Gradio section to launch the chat interface.

Only run the complaint confirmation example once if you want to create a demonstration ticket. Do not publish your API key.

## Example Questions

- What is the refund policy for delays?
- هل يوجد خصم للطلاب؟
- Check M2 on 2026-11-01.
- Can I get a refund for a delay on M2 on 2026-11-01? It was not announced in advance.

## Evaluation Results

The Python refund rules passed all 15 test cases, giving an accuracy of **100% on the tested cases**.

The assistant was evaluated using 10 golden dataset questions with two retrieval settings.

| Metric | k=2 | k=4 |
| --- | ---: | ---: |
| Answer correctness | 80% | 40% |
| Behavior accuracy | 80% | 50% |
| Required citation match | 80% | 40% |
| Overall pass rate | 70% | 40% |
| Evaluation errors | 0 | 4 |

The `k=4` run was affected by Groq rate limits, so the results do not establish which retrieval setting is better overall.

The notebook also successfully demonstrated trip status lookup, preliminary refund eligibility, and complaint ticket creation (example ticket: DT-1002).

### Failed Cases and Evaluation Notes

- General metro refund questions were incorrectly treated as specific trip inquiries.
- Bus refund policy answers did not fully match the reference answer.
- One ineligible refund case failed the behavior check in the `k=2` run.
- Four cases in the `k=4` run encountered API rate limits.

During development, citation parsing was adjusted to accept spaces inside citation brackets, and the agent workflow was corrected to support trip lookup and complaint confirmation. The final evaluation compares two retrieval settings; a controlled before-and-after improvement was not measured. Token usage was not recorded, so cost per 1,000 requests was not estimated.

## Limitations

- Some general refund policy questions were not answered correctly.
- The assistant depends on Groq API availability and usage limits.
- The Gradio interface launched successfully, but final end-to-end interaction through the interface could not be verified.
- The project uses synthetic data and is intended for educational purposes, not real transit operations.

## Future Improvements

- Improve routing between general policy questions and specific trip requests.
- Improve policy answer completeness and citation matching.
- Handle API rate limits with retries and backoff.
- Complete end-to-end testing of the optional Gradio interface.
- Expand evaluation coverage and record token usage for cost estimation.

## What I Learned

Through this project, I learned how to connect a language model to an application, retrieve information using RAG, create structured outputs, use tools in an AI agent, and evaluate the results using test cases. I also learned how to handle API errors and build a simple chatbot interface.

## Project Files

- `Darb_Fares_Refunds_Capstone.ipynb` — main project notebook (rename the downloaded notebook if needed).
- `darb.py` — course-provided supporting module.
- `README.md` — project documentation.

The supplied `darb.py` contains synthetic policies and trip data. Include the evaluation cases and results with the submission, and preserve the original Academy folder structure for any additional course data files used. Screenshots are optional.

## Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy).
