---
name: reddit-ai-trends
description: Searches Reddit for the top 10 trending AI applications or tools released or discussed in the last month. Use this skill when the user wants to stay updated on the latest AI trends from the Reddit community.
---

# Reddit AI Trends Skill

This skill enables the agent to fetch and summarize the most popular AI applications currently trending on Reddit.

## Instructions

1.  **Formulate Search Query**: Use `search_web` to search for trending AI applications on Reddit.
    - Example query: `site:reddit.com "AI application" or "AI tool" trending last month` or `site:reddit.com/r/ArtificialInteligence trending AI tools January 2026`.
2.  **Filter for Recency**: Ensure the results are from the last 30 days.
3.  **Extract 10 Apps**: Identify 10 unique AI applications mentioned in the top Reddit threads.
4.  **Summarize Results**: For each app, provide:
    - **Name**: The name of the application.
    - **Reddit Context**: A brief summary of why it's trending or what users are saying.
    - **Link**: A link to the Reddit thread or the application's website (if found).

## Best Practices
- Focus on subreddits like `/r/ArtificialInteligence`, `/r/MachineLearning`, `/r/OpenAI`, and `/r/ChatGPT`.
- Look for "monthly roundup" or "best of" threads.
- Avoid duplicate entries.
