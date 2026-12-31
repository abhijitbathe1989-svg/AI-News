# AI NEWS — Global AI & Technology

**Marathi-first independent digital newsroom.**

AI NEWS is a standalone technology news brand covering artificial intelligence, AI research, agentic systems, robotics, semiconductors, cybersecurity, science, space and global technology developments.

## Website features
- Responsive desktop and mobile-first layout
- Marathi-first editorial identity
- News feed powered by `news.json`
- Search across story titles, summaries, regions and categories
- Category filters and sorting
- Save/bookmark stories locally in the browser
- Light/dark theme toggle
- Responsive mobile navigation
- Direct links to original reporting and sources

## Add a story

Edit `news.json` and add objects using this structure:

```json
[
  {
    "id": "unique-story-id",
    "title": "मराठी बातमीचे शीर्षक",
    "summary": "तथ्यांवर आधारित मराठी सारांश.",
    "category": "AI",
    "region": "Global",
    "date": "2027-01-01",
    "source": "https://example.com/original-story"
  }
]
```

Supported categories: `AI`, `Research`, `Industry`, `Robotics`, `Science`, `Cybersecurity`, `India`.

## Editorial standards
1. Verify the original source, publication date and material claims before publication.
2. Include a direct source link for every story.
3. Clearly distinguish confirmed facts, analysis and opinion.
4. Use only original, licensed, public-domain or otherwise authorized images.
5. Correct material errors transparently.
6. Do not publish fabricated, duplicated or unverified stories.

The current feed is intentionally empty until stories have been checked. The interface does not imply that a story has been verified merely because it appears in the data file.

## Publish with GitHub Pages
In repository **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save. GitHub will provide the published URL when deployment completes.

Repository: https://github.com/abhijitbathe1989-svg/AI-News
