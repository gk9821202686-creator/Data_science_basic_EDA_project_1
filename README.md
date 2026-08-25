# Data_science_basic_EDA_project_1

# User Profile Extraction & Filtering Pipeline

A Python-based data processing pipeline that parses raw dashboard text data, cleans and converts it into structured JSON format, and applies custom conditional logic to filter users based on specific profile criteria (Followers, Following, Bio, and Interests).


##  Tech Stack & Requirements

* **Language:** Python 3.8+

##  Project Features

1. **Text Parsing & Cleaning:** Uses Regular Expressions (Regex) to extract key profile fields from raw dashboard paste/scrapes.
2. **Data Normalization:** 
   * Converts comma-separated string numbers (e.g., `"1,500"`) into pure integers (`1500`).
   * Splits string tags (e.g., `"Python, ML"`) into clean Python lists (`["Python", "ML"]`).
3. **Structured Storage:** Converts cleaned profile data into a well-formatted `Insta_data.json` file.
4. **Conditional Filtering:** Uses custom `if-else` rules to identify target profiles matching follower thresholds, bio keywords, or specific interest tags.

---

## Workflow

```text
[ Raw Scraped Text ]
        │
        ▼ (Regex Extraction & Cleaning)
[ Structured Dictionary ]
        │
        ▼ (Saved as Insta_data.json)
[ Local JSON File ]
        │
        ▼ (If-Else Filter Logic)
[ Matched Profiles Output ]
