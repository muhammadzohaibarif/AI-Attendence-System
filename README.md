<div align="center">

# 🎓 Classroom Attendance AI

### One classroom photo. Recognized faces. Teacher-verified attendance.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

**Programming for AI** · Section A · **Group 6**, led by Saad

[Features](#-features) · [How It Works](#-how-it-works) · [Getting Started](#-getting-started) · [Our Journey](#-our-journey) · [Roadmap](#-roadmap)

</div>

---

## 📖 About

**Classroom Attendance AI** takes a group photograph of a class, finds the faces, matches them with registered students and prepares the attendance list. The teacher stays in control and checks every entry before saving.

## ✨ Features

| | Feature | Description |
|:-:|:--|:--|
| 🔍 | **Face detection** | Locates faces in a classroom photo with YuNet |
| 🧠 | **Face recognition** | Matches faces with registered students using SFace |
| 🛡️ | **Unknown rejection** | Weak or unclear matches are not given a student's name |
| 👤 | **One student, one entry** | Each roll number is counted only once |
| ✏️ | **Teacher review** | Attendance can be corrected before saving |
| 💾 | **Local storage** | Records are kept in SQLite on your own computer |
| 📥 | **CSV export** | Download the attendance sheet |

## ⚙️ How It Works

```
📷 Upload  →  🔍 Detect  →  🧠 Recognize  →  ✏️ Verify  →  💾 Save
```

Recognized students start as **Present** and everyone else as **Absent**. A face is accepted only if its similarity is at least **0.50** and it beats the second-best match by at least **0.08**. These values are still provisional.

## 🚀 Getting Started

```bash
conda activate M_Zohaib_Arif
cd C:\Users\Lassani\Classroom_Attendance_AI
streamlit run app.py
```

Then open **http://localhost:8501**. For the light theme, keep `config.toml` inside the `.streamlit` folder.

## 🗂️ Project Structure

```
Classroom_Attendance_AI/
├── 📄 app.py                  # Streamlit interface
├── 📁 .streamlit/             # Theme settings
├── 📁 ai_engine/              # recognition.py
├── 📁 backend/                # database.py
├── 📁 models/                 # YuNet, SFace, student embeddings
├── 📁 attendance_records/     # attendance.db
├── 📁 dataset/                # Student and group photos
├── 📁 notebooks/
└── 📁 tests/
```

## 🛠️ Our Journey

- ✅ Registered **9 students** and generated their face embeddings
- ✅ Tested detection on group photos and filtered out a small background face
- ✅ Created the attendance table and saved our first session (**4 present, 5 absent**)
- ✅ Built separate database and recognition modules
- ✅ Built the Streamlit app with face-by-face diagnostics
- ✅ Redesigned the interface in a formal navy, gold and ivory theme

## 📊 Test Snapshot

Full group photo, 1280 × 960: **9 faces detected · 4 recognized · 5 unknown · 0 duplicates**

| Recognized Student | Similarity |
|:--|:-:|
| Husnain Abbas | `0.7591` |
| Talha Malik | `0.7451` |
| M Usama Saeed | `0.6714` |
| Azhar Ul Hasan | `0.6205` |

> This is an early test on very little data, not a measured accuracy score.

## 🧗 Challenges We Faced

| Challenge | Outcome |
|:--|:--|
| Background faces being detected | 🟡 Partly solved by cropping and size filtering in notebook tests |
| Strangers matched to registered students | 🟢 Rejected on our test photo using thresholds |
| `localhost:8501` showing an error | 🟢 Fixed an apostrophe that broke the code |
| `__file__` and `%%writefile` errors in Jupyter | 🟢 Solved by writing the full code to `app.py` |
| Interface looking basic and dark | 🟡 Redesigned, still to be checked on our PC |
| Azhar shown as Unknown in the app | 🔴 Open |
| Blurry or small faces not recognized well | 🔴 Open |

## 🗺️ Roadmap

- [ ] Run the new interface with our real backend
- [ ] Test one full session from upload to saved record
- [ ] Fix the missed recognition
- [ ] Add better registration photos and a blur check
- [ ] Measure precision, recall and F1-score
- [ ] Prepare the exhibition presentation and demo

## 🔒 Privacy

Student photos, face embeddings and attendance records are personal data. Use them only with consent and never upload them publicly.

---

