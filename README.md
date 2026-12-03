# Katy High School Artificial Intelligence Club

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/13ck/khs-ai-club)


Notebooks, datasets, and environment configurations for the Katy High School Artificial Intelligence Club's meetings. Everything runs directly in the browser on a school Chromebook.

---

## Getting Started

### Running a Meeting Notebook
1. Click the **Open in GitHub Codespaces** badge above (or click **Code → Codespaces → Create codespace on main**).
2. Open today's meeting folder in the left sidebar and click `lesson.ipynb`.
3. If prompted to select a kernel in the top right, choose **Python 3.13**.

### Saving Your Work Before You Leave
Codespaces are temporary, so for members to stay well within free monthly storage limits between meetings:
1. Right-click your `lesson.ipynb` file in the left sidebar and click **Download** to save a copy to your Google Drive or device.
2. Open [github.com/codespaces](https://github.com/codespaces), click **`...`** next to your workspace, and select **Delete**.

> **Tip:** Visit [github.com/settings/codespaces](https://github.com/settings/codespaces) once and set **Default retention period** to **1 day** so inactive workspaces clean up automatically.

---

## Curriculum & Meeting Schedule

Meetings run 35 to 40 minutes every other week. Each notebook starts with working code examples to modify before building toward independent exercises at the end.

### 2026-2027 Curriculum

| # | Folder | Topic | Tools |
| :-: | :--- | :--- | :--- |
| **01** | [`01-data`](./2026-2027%20Curriculum/01-data) | Loading CSV datasets, inspecting tables, and filtering rows | `pandas` |
| **02** | [`02-visualization`](./2026-2027%20Curriculum/02-visualization) | Plotting trends, distributions, and correlations before modeling | `matplotlib`, `seaborn` |
| **03** | [`03-regression`](./2026-2027%20Curriculum/03-regression) | Predicting continuous values with Linear Regression and interactive sliders | `LinearRegression`, `ipywidgets` |
| **04** | [`04-trees`](./2026-2027%20Curriculum/04-trees) | Training Decision Tree classifiers and plotting decision rules | `DecisionTreeClassifier`, `plot_tree` |
| **05** | [`05-validation`](./2026-2027%20Curriculum/05-validation) | Train/test splits, diagnosing overfitting, and evaluating accuracy | `train_test_split`, `accuracy_score` |
| **06** | [`06-clustering`](./2026-2027%20Curriculum/06-clustering) | Discovering groups in unlabeled datasets using K-Means | `KMeans` |
| **07** | [`07-nlp`](./2026-2027%20Curriculum/07-nlp) | Converting text into word-frequency matrices to classify messages | `CountVectorizer`, `MultinomialNB` |
| **08** | [`08-capstone`](./2026-2027%20Curriculum/08-capstone) | Conducting a self-paced exploratory study on feature ablation, model sensitivity, and performance limits | `RandomForestClassifier`, `permutation_importance`, `matplotlib` |

> **Tip:** Feel free to run experiments and labs in local environments on your own personal devices if you have them available.

---

## Repository Structure

- **`.devcontainer/devcontainer.json`**: Defines the cloud development container, sets a 2-core Python 3.13 runtime, and installs the VS Code Python and Jupyter extensions automatically.
- **`requirements.txt`**: Specifies the Python packages installed on container creation (`numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, and `ipywidgets`).
- **`##-topic`**: Lesson directories holding starter notebooks (`lesson.ipynb`), answer keys (`solutions.ipynb`), and local CSV datasets.

---

## Repository Maintenance

- **Adding Lessons**: Open a meeting folder on GitHub and click **Add file → Upload files** to upload `lesson.ipynb`, `solutions.ipynb`, and any dataset files.
- **Updating Dependencies**: Review and update package versions in `requirements.txt` once over the summer before the fall interest meeting.
- **Officer Transitions**: Add incoming officers with Admin access under **Settings → Collaborators** each spring.

---

## 2026–2027 Leadership

### Executive Officers

| Role | Name | Grad Year | Responsibilities |
| :--- | :--- | :---: | :--- |
| **President** | Jeevan Manoharan | 2028 | Club direction, meeting facilitation, faculty sponsorship |
| **Vice President** | Liam Knowles | 2028 | Workshop setup, member onboarding, events |
| **Secretary** | Sidhant Bera | 2028 | Meeting records, attendance tracking, member communications |
| **Treasurer** | Corey Kouame | 2028 | Club finances, ML curriculum design, repository infrastructure |

### Committee Chairs

| Role | Name | Grad Year | Responsibilities |
| :--- | :--- | :---: | :--- |
| **Social Media** | Chance Costello | 2028 | Digital outreach, club announcements, graphic content |
| **Public Relations** | Michael Ehiwario | 2028 | Campus promotion, member recruitment, external outreach |
| **Event Manager** | Aarav Dekate | 2029 | Meeting logistics, room scheduling, club events |
