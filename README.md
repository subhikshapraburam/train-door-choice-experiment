# 🚆 Train Door Choice Experiment

> **Which train door do passengers choose, and what would make them pick a different one?**
> A complete discrete choice experiment (DCE): efficient survey design, automatically generated scenario images, an online survey app built with Streamlit, and a multinomial logit (MNL) model estimated from real responses.

Group project · RWTH Aachen University

---

## Why it matters

At busy stations, passengers bunch up at a few train doors. That slows boarding, causes delays and leaves other parts of the train half empty. If operators understand **what drives door choice** (walking distance, crowding, obstacles, real-time information, fare incentives), they can **nudge passengers toward less busy doors**, for example with crowding displays or small discounts.

## Pipeline

```
1. Choice design ──► 2. Image generation ──► 3. Survey app ──► 4. MNL model
   (choicedesign)        (Pillow)               (Streamlit +      (Biogeme)
                                                 Google Sheets)
```

### 1 · Efficient choice design
- **12 choice sets**, each comparing two doors (**A** vs **B**), plus an opt-out option
- **11 attributes**, generated as an efficient design with `choicedesign` and `biogeme`:

| Code | Attribute | Levels |
|---|---|---|
| D2D | Walking distance to the door | 0, 10, 30, 70 m |
| D2E | Distance from the door to the exit at the destination | 0, 40, 80 m |
| O | Obstacle on the way | no / yes |
| CD | People waiting at the door | 0, 5, 10 |
| CP | Crowding on the platform | 1, 4 people/m² |
| CTD | Crowding traffic-light display | none / green / yellow / red |
| D | Fare discount for using this door | 0, 10, 25, 50 % |
| T2DR | Time until the train arrives | 1, 2, 4 min |
| T2DS | Time until the next train | 0, 5, 10 min |
| TS | Shift to the next train | no / yes |
| TR | Door change on the previous trip | none / door change / no change |

- **Realism constraints** rule out impossible scenarios (for example, no obstacle when you're already standing at the door; both doors share the same train arrival time)
- **Quality checks:** every attribute level appears, levels are balanced, attributes aren't correlated with each other, and no choice set has a door that's better on every attribute

### 2 · Dynamic scenario images
Python/Pillow scripts **build a picture of every door option**. They layer crowd figures, obstacles and crowding-display icons onto a platform background, using the exact attribute values from the design. Respondents **see** each scenario instead of just reading numbers.

### 3 · Online survey (Streamlit)
- Explains every attribute, then runs **comprehension checks** before the survey starts
- Rotates **four travel contexts** across participants: with friends and luggage · business traveller in a hurry · alone with a backpack · in a group with a bike
- Shows the two door pictures side by side with their attribute values, then collects optional demographics
- Saves responses live to **Google Sheets** through a service account (`gspread`)

### 4 · Choice model (Biogeme MNL)
- **52 participants → 624 choices**, reshaped into long format
- A multinomial logit model with 16 estimated parameters (attribute effects + constants for door B and opt-out)

## Key findings

| Effect on choosing a door | Estimate | Significant? |
|---|---|---|
| Longer walk to the door (per m) | −0.040 | ✅ p < 0.001 |
| Longer distance to the exit (per m) | −0.017 | ✅ p < 0.001 |
| Obstacle on the way | −0.97 | ✅ p < 0.001 |
| More people waiting (per person) | −0.21 | ✅ p < 0.001 |
| Platform crowding | +0.09 | ❌ n.s. |
| Crowding display shown (green / yellow / red vs none) | +1.56 / +1.14 / +1.65 | ✅ p < 0.001 |
| Fare discount (per %) | +0.056 | ✅ p < 0.001 |
| Shifting to the next train | −1.45 | ✅ p < 0.01 |
| Door change on previous trip | −0.94 | ✅ p < 0.001 |

**What this means:**
- Passengers clearly **avoid long walks, obstacles and doors where people are already waiting**.
- **Discounts work as a nudge.** Comparing coefficients gives rough trade-offs: about **0.7 % discount per extra metre walked**, **about 4 % per extra person waiting**, and **about 17 % to make up for an obstacle**.
- **Showing a crowding display at all makes a door more attractive**, whatever colour it shows. That suggests passengers value real-time information in itself.
- People **strongly dislike waiting for the next train** to get a better door.

## Repository structure

```
train-door-choice-experiment/
├── 1_choice_design/
│   ├── choice_set_design.ipynb      # efficient design + quality checks
│   └── optimized_design.csv         # final 12 choice sets
├── 2_image_generation/
│   ├── notebooks/                   # one script per choice set (1–12)
│   ├── elements/                    # background, crowd, obstacle, display icons
│   └── generated/                   # final scenario images
├── 3_survey_app/
│   ├── app.py                       # Streamlit survey
│   ├── images/                      # CS{n}{A|B}.png shown in the survey
│   ├── requirements.txt
│   └── .streamlit/secrets.toml.example
├── 4_mnl_model/
│   └── mnl_model.ipynb              # Biogeme MNL estimation
└── README.md
```

## Run the survey app locally

```bash
git clone https://github.com/SubhikshaArcotPraburam/train-door-choice-experiment.git
cd train-door-choice-experiment/3_survey_app
pip install -r requirements.txt
```

The app saves responses to a Google Sheet. Create a Google Cloud **service account**, share your sheet with it, then copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and fill in your own values:

```toml
[gspread]
type = "service_account"
project_id = "your-project-id"
private_key_id = "..."
private_key = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
client_email = "your-service-account@your-project.iam.gserviceaccount.com"
client_id = "..."
token_uri = "https://oauth2.googleapis.com/token"
gsheet_key = "your-google-sheet-id"
```

```bash
streamlit run app.py
```

> 🔒 `secrets.toml` and any `credentials.json` are listed in `.gitignore`. Never commit them.

## Tech stack

`Python` · `choicedesign` · `Biogeme` · `pandas` · `NumPy` · `Pillow` · `Streamlit` · `gspread` / Google Sheets API · `matplotlib` · `seaborn`

## Data & privacy

The raw survey responses aren't published, to protect participants' privacy. The design matrix and model code are included, so the full method can be reproduced.

## Team

Group 4, RWTH Aachen University

- Subhiksha Arcot Praburam: *[your role, e.g. survey app & data pipeline, choice design]*
- *[Teammate name]*
- *[Teammate name]*
- *[Teammate name]*
