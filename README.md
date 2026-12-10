# Sales & Marketing Research Agent (`smolagents` + Gemini)

An interactive `CodeAgent` built with [`smolagents`](https://sy9s79k6xil-496ff2e9c6d22116-0-colab.googleusercontent.com/outputframe.html?vrz=colab-external_20261207-060052_RC00_1037996327), powered by Gemini (`gemini-3.5-flash-lite`) via the OpenAI-compatible Gemini endpoint, and launched with a `GradioUI` interface. It helps sales and marketing workflows research company news, check prospect ICP alignment, and verify local business hours across timezones.

## Features

- **`score_sales_prospect`**: Queries public company summary data and checks alignment against a target industry and product pitch.
- **`get_current_time_in_timezone`**: Fetches the current local date and time for a given `pytz` timezone (useful for checking outreach hours).
- **Web Search (`DuckDuckGoSearchTool`)**: Searches recent news and market updates for target accounts.
- **Interactive UI (`GradioUI`)**: Launches a chat interface to test prompts and inspect step-by-step execution logs.

## Setup in Google Colab

1. Install required packages in a setup cell:
   ```python
   !pip install -q "smolagents[openai]" pytz ddgs
