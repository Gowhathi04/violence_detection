# AI-Based Real-Time Violence Detection & Intelligent Alert System

## Requirements
- Python 3.10+
- Webcam
- Twilio Account (for SMS & Calls)
- SMTP Email Account

## Installation

1. Clone the repository
```bash
git clone https://github.com/your-username/violence_detection.git
cd violence_detection
```

2. Create a virtual environment
```bash
python -m venv venv
```

3. Activate the virtual environment

**Windows**
```bash
venv\Scripts\activate
```

**Linux/macOS**
```bash
source venv/bin/activate
```

4. Install dependencies
```bash
pip install -r requirements.txt
```

5. Create a `.env` file in the project root

```env
TWILIO_SID=YOUR_TWILIO_SID
TWILIO_AUTH_TOKEN=YOUR_TWILIO_AUTH_TOKEN
TWILIO_PHONE_NUMBER=YOUR_TWILIO_PHONE_NUMBER
```

6. Configure email credentials in `alerts.py` or use environment variables.

7. Add your trained violence detection model and known face images to the appropriate folders.

## Run the Project

```bash
python detect_live_full_communication.py
```

## Output

- Detects violence from live webcam feed.
- Identifies known faces.
- Captures unknown faces.
- Stores evidence images.
- Sends Email, SMS, and Phone Call alerts automatically.

## Note

Do **not** upload `.env`, API keys, passwords, or authentication tokens to GitHub. Add `.env` to your `.gitignore` file.
