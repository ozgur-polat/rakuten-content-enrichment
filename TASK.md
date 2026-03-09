# AI-Powered Content Enrichment System - Technical Test

## Overview

Welcome! This technical test is designed to evaluate your ability to design and implement AI solutions for real-world problems.

**Time expectation**: 2-3 hours maximum

## The Challenge

Rakuten TV has thousands of movies and TV shows in its catalog. Currently, the metadata (descriptions, tags, mood, themes) is inconsistent and often incomplete. This affects content discovery and recommendation quality.

**Your task**: Build a prototype system that uses AI to automatically enrich content metadata.

## What You Need to Build

### 1. Prompt Design

Design prompts that can:
- Analyze a movie/show title and basic description
- Extract or generate: genre tags, mood/tone, target audience, key themes, similar content suggestions
- Ensure outputs are structured and consistent
- Handle edge cases (foreign films, documentaries, niche content)

### 2. Technical Implementation

Build a **working prototype** that:
- Takes the provided content list as input (see `content_sample.json` or `content_sample.csv`)
- Calls an LLM API (OpenAI, Anthropic, or any you prefer) with your designed prompts
- Processes the responses and structures the output
- Saves enriched metadata to a file (JSON, CSV, or any structured format)

**You choose**:
- **Programming language**: Python, JavaScript/Node.js, Go, Java, or whatever you're most comfortable with
- **No-code/Low-code tools**: Zapier, Make.com, n8n, or similar automation platforms are also acceptable
- **Implementation format**: CLI script, Jupyter notebook, simple web interface, automation workflow, or any format that demonstrates the concept
- **LLM API**: OpenAI, Anthropic, open-source models, or any AI service
- **Output format**: JSON, CSV, database, or any structured format

**Technical requirements**:
- Must actually call an AI/LLM API
- Should process multiple items (at least 10 from our sample)
- Code should be readable and structured
- Must be runnable (provide clear instructions)

### 3. Documentation

Create a README.md file with:
- Setup instructions and dependencies
- How to run your solution
- Your prompt templates (either here or in separate file/code comments)
- Rationale for choosing the technology used in the test

## Input Data

We've provided sample content data in two formats (use whichever you prefer):
- `content_sample.json` - JSON format
- `content_sample.csv` - CSV format

Each entry contains:
- `content_id`: Unique identifier
- `title`: Movie/show title
- `year`: Release year
- `basic_description`: Short description
- `existing_genres`: Current genre tags (may be incomplete)

## Expected Output

Your solution should produce enriched metadata for each content item. The exact structure is up to you, but should include enhanced information such as:

- Detailed genre tags
- Mood/tone descriptors
- Key themes
- Target audience
- Similar content suggestions
- Content warnings (if applicable)
- Viewing context recommendations

**Example output structure** (you can modify this):

```json
{
  "content_id": "12345",
  "title": "The Shawshank Redemption",
  "enriched_metadata": {
    "detailed_genres": ["Drama", "Prison Drama", "Hope & Redemption"],
    "mood": ["Inspiring", "Emotional", "Thoughtful"],
    "themes": ["friendship", "hope", "injustice", "perseverance"],
    "target_audience": ["Adults", "Drama enthusiasts"],
    "similar_content_suggestions": ["The Green Mile", "Escape from Alcatraz"],
    "content_warnings": ["Violence", "Prison setting"],
    "viewing_context": ["Evening watch", "Thoughtful viewing"]
  }
}
```

## Deliverables

Please provide:

1. **Your implementation**:
   - Code/scripts/workflow files
   - Dependencies file if applicable (requirements.txt, package.json, etc.)
   - Configuration files if needed

2. **Output file**:
   - Enriched metadata for all sample content items

3. **Documentation**:
   - README.md file with setup and run instructions
   - Your prompt templates (in code, separate file, or documented in the README.md file)

4. **Submission**:
   - Share via GitHub repository, zip file, or any method that works for you
   - Ensure we can run your solution

## Evaluation Criteria

We'll evaluate based on:

**Prompt Engineering**:

- Quality and thoughtfulness of prompts
- Consistency of outputs
- Handling of edge cases
- Structure and clarity

**Technical Implementation**:

- Code quality and organization
- Technology choices and justification
- Actually works when we run it
- Appropriate use of chosen tools/APIs

**Documentation and follow-up Interview Discussion**:

- Clarity of the provided documentation
- Ability to explain and justify decisions
- Understanding of production considerations and scalability
- Communication and strategic thinking

## Important Notes

- **Time limit**: Don't spend more than 3 hours on this
- **AI assistants**: You're welcome to use GitHub Copilot, ChatGPT, Claude Code, or similar tools
- **Keep it simple**: This is a prototype, not production-ready code
- **Be ready to discuss**: We'll ask you to walk through your solution and explain your decisions in a follow-up interview

## Questions?

If you have any questions about the test, please reach out to us.

Good luck! We're excited to see your approach.
