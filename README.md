# FaceRecognX

A Flask attendance prototype that matches webcam images against enrolled face encodings. Teachers can register students, capture attendance and review a daily roster.

## How a session works

1. An administrator creates a teacher account. The teacher signs in and enters a student's details.
2. The [registration page](templates/register_student.html) captures face samples from multiple angles. The Python backend computes encodings and stores them in MongoDB.
3. The [capture page](templates/capture_attendance.html) sends frames to `POST /api/mark_attendance`. The application compares encodings and checks for an existing attendance record for the day.
4. The teacher reviews the [daily attendance view](templates/daily_attendance.html) and checks any uncertain matches.

## Local setup

Install Python, a working webcam and the native prerequisites for dlib. Review [mongo_config.py](mongo_config.py) and point your local configuration at an isolated MongoDB test database before starting.

```sh
python -m pip install -r requirements.txt
python app.py
```

Open [the local app](http://127.0.0.1:5000/) and allow camera access only during a test session.

**Known issue** — [app.py](app.py) requests `teacher_dashboard.html`, while the [tracked template](templates/teacher_dashboard.ht) ends in `.ht`. The teacher dashboard may raise a missing-template error.

## Data handling

Use consenting test participants and a separate database. Face encodings are sensitive biometric data. Limit access, remove test records when finished and provide a manual way to correct attendance. Lighting, pose and camera quality can affect matching.
