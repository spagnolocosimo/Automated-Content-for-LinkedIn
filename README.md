# Automated LinkedIn Content Workflow

## Overview
This project automates the process of creating and publishing LinkedIn company updates using **Zapier**, **Google Sheets**, and **ChatGPT**. It is designed to streamline social media management by generating AI-powered content and posting it on a schedule without manual intervention.

---

## Workflow Steps
1. **Schedule by Zapier**  
   Triggers every weekday to start the automation.

2. **Formatter by Zapier**  
   Formats the current date and time for use in the post.

3. **Google Sheets**  
   Looks up a row from a spreadsheet containing topics or data for the post.

4. **ChatGPT (OpenAI)**  
   Generates engaging LinkedIn content based on the spreadsheet data.

5. **Delay by Zapier**  
   Adds a controlled delay before publishing (optional for timing optimization).

6. **LinkedIn**  
   Posts the generated content as a company update.

---

## Features
- **Fully Automated**: No manual posting required.
- **AI-Powered Content**: Uses ChatGPT to create professional and engaging posts.
- **Customizable**: Easily adjust schedule, spreadsheet data, and prompt templates.
- **Scalable**: Add more rows in Google Sheets for continuous posting.

---

## Setup Instructions
1. **Create a Google Sheet** with columns for topics, keywords, or any data you want to include in posts.
2. **Set up Zapier**:
   - Add the steps shown in the workflow image.
   - Connect Google Sheets, OpenAI, and LinkedIn accounts.
3. **Configure ChatGPT Prompt**:
   - Define how the content should be generated (tone, length, hashtags, etc.).
4. **Test the Zap** to ensure everything works as expected.
5. **Activate the Zap** and let the automation run daily.

---

## Benefits
- Saves time and effort for marketing teams.
- Maintains consistent posting schedule.
- Improves engagement with AI-generated, high-quality content.

---

## Tech Stack
- **Zapier**
- **Google Sheets**
- **OpenAI (ChatGPT)**
- **LinkedIn API**

---

### License
This project is licensed under the MIT License.

---

Author: [Cosimo Spagnolo](https://www.linkedin.com/in/cosimospagnolo)
