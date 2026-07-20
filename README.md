<div align="center">
   <h1>ID Document Liveness Detection Docker</h1>
   <img src=https://miniai.live/wp-content/uploads/2024/02/logo_name-1-768x426-1.png alt="MiniAiLive Logo"
   width="300">
</div>

## Welcome to the [MiniAiLive](https://www.miniai.live/)!
Welcome to the ID Document Liveness Detection Docker! MiniAiLive's Complete Document Liveness Detection Solution for Digital Onboarding here!
With 70% of fraud in digital onboarding and KYC happening with document fraud—or document presentation attacks—identity verification is a critical line of defense against the financial and reputational damage of document fraud. That's where document liveness detection software comes in. It detects when an identity document is not genuine but instead a document presentation attack.
With our product suite, you can address the three most common presentation attacks universally across all the common types of identity documents anywhere in the world without needing to train on document templates.
Try it out today!

> **Note**
>
> - Our SDK is fully on-premise, processing all happens on hosting server and no data leaves server.

## Table of Contents

- [Installation Guide](#installation-guide)
- [API Details](#api-details)
- [Gradio Demo](#gradio-demo)
- [Python Test API Example](#python-test-api-example)

## ID-LivenessSDK Docker Installation Guide

### Prerequisites

- Linux OS (Ubuntu recommended)
- Python 3.6+
- CPU: 2 cores or more
- RAM: 8 GB or more
- Docker installed ([Install Docker](https://docs.docker.com/engine/install/))

### Installation Steps

#### Step 1: Clone the Repository

```sh
git clone https://github.com/MiniAiLive/ID-DocumentLivenessDetection-SDK-Docker.git
cd ID-DocumentLivenessDetection-SDK-Docker
```

#### Step 2: Download the Docker Image from Google Drive

The Docker image is hosted on Google Drive. Use one of the following methods to download it.

**File details:**
- Google Drive File ID: `1LOOg0otEIMZc7-08ePUxWmYfMwt-YamO`
- Expected filename: `MiniAiLive-IDLiveSDK-DockerImg.tar`

---

**Method A — Browser Download (simplest):**

1. Click this link: [Download On-premise Server Installer](https://drive.google.com/file/d/1LOOg0otEIMZc7-08ePUxWmYfMwt-YamO/view?usp=sharing)
2. Click the **Download** button (top-right)
3. If prompted "Google Drive can't scan this file for viruses", click **Download anyway**
4. The file will be saved to your `~/Downloads` folder

**Method B — Command-line with `gdown` (recommended for servers):**

Use the `gdown` Python tool — it handles Google Drive's large-file confirmation automatically.

```sh
# Install gdown
pip install gdown

# Download the file using the Google Drive file ID
gdown https://drive.google.com/uc?id=1LOOg0otEIMZc7-08ePUxWmYfMwt-YamO

# The file will be saved as MiniAiLive-IDLiveSDK-DockerImg.tar in the current directory
```

**Method C — Command-line with `wget` (if gdown is unavailable):**

```sh
# Requires Google Drive's confirmation cookie for large files
wget --load-cookies /tmp/cookies.txt \
  "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1LOOg0otEIMZc7-08ePUxWmYfMwt-YamO' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=1LOOg0otEIMZc7-08ePUxWmYfMwt-YamO" \
  -O MiniAiLive-IDLiveSDK-DockerImg.tar && rm -rf /tmp/cookies.txt
```

#### Step 3: Load the Docker Image

Navigate to your download folder and load the Docker image:

```sh
cd ~/Downloads
sudo docker load -i MiniAiLive-IDLiveSDK-DockerImg.tar
```

<div align="center">
   <img src=https://github.com/user-attachments/assets/883ee01e-ee21-45ac-92da-7cecaf902b54 alt="Docker Load">
</div>

You can refer to our documentation at https://docs.miniai.live

#### Step 4: Request a License

Generate a License Request file using the `MiRequest_IDLiveSDK` binary (located in the cloned repo):

```sh
cd ~/ID-DocumentLivenessDetection-SDK-Docker
sudo chmod 777 ./MiRequest_IDLiveSDK
sudo ./MiRequest_IDLiveSDK request /home/ubuntu/Downloads/trial_key.miq
```

<div align="center">
   <img src=https://github.com/user-attachments/assets/2f3ca90f-5b1e-4481-8319-e3737c2fb516 alt="License Request">
</div>

This creates a license request file (`trial_key.miq`). Send it to us via email or WhatsApp. We will send you the license file (`.mis`) based on your unique request.

#### Step 5: Run the Server

Install chrony (time synchronization) and start the server with your license file:

```sh
sudo apt update
sudo apt install chrony -y
sudo chmod 777 ./run_idliveness_docker
sudo ./run_idliveness_docker /home/ubuntu/Downloads/trial_key.mis 8093 mini-idlivesdk-server
```

<div align="center">
   <img src=https://github.com/user-attachments/assets/325b75d8-8f3e-450d-a20e-2db685a421bb alt="Run Server">
</div>

#### Step 6: Verify Installation

Check that the server is running and listening on the expected port:

```sh
sudo netstat -tnpl
```

You should see port `8093` listed. If so, the server has been installed and started successfully.

<div align="center">
   <img src=https://github.com/user-attachments/assets/66ecad16-496e-4744-aa27-57ac915442d4 alt="Verify Port">
</div>

## ID-LivenessSDK API Details

### Endpoint

- `POST http://127.0.0.1:8093/api/check_id_liveness` — ID Document Liveness Detection (file upload)
- `POST http://127.0.0.1:8093/api/check_id_liveness_base64` — ID Document Liveness Detection (base64)

### Request

- **URL:** `http://127.0.0.1:8093/api/check_id_liveness`
- **Method:** `POST`
- **Form Data:**
  - `image`: The image file (PNG, JPG, etc.) to be analyzed. Provided as a file upload.
<img width="1049" alt="API file upload" src="https://github.com/user-attachments/assets/d8c35a5a-3556-4975-b457-a3e601a7d730">

- **URL:** `http://127.0.0.1:8093/api/check_id_liveness_base64`
- **Method:** `POST`
- **Raw Data (JSON):**
  ```json
  {
     "image": "--base64 image data here--"
  }
  ```
<img width="1049" alt="API base64" src="https://github.com/user-attachments/assets/6621a288-6bcf-4703-bba2-60c35c05fe84">

### Response

The API returns a JSON object with the ID document liveness detection details. Example:

<div align="center">
   <img src="https://github.com/user-attachments/assets/e1c03a1b-d29a-495c-891a-26cc48a0a481" />
</div>

## Gradio Demo

We include a Gradio demo to showcase the ID Document Liveness Detection SDK.

### How to Run the Gradio Demo

1. **Install Python dependencies** (from the cloned repo root):
   ```sh
   pip install -r requirements.txt
   ```

2. **Run the Gradio app:**
   ```sh
   cd gradio
   python app.py
   ```

3. Open your browser to `http://127.0.0.1:8083` and upload an ID document image to test.

## Python Test API Example

Here is a Python script to interact with the API. You can adapt it to other languages (C++, C#, Ruby, Java, JavaScript, etc.).

### Prerequisites

- Python 3.6+
- `requests` library (`pip install requests`)

### Example Script

```python
import requests

# URL of the API endpoint
url = 'http://127.0.0.1:8093/api/check_id_liveness'

# Path to the image file you want to send
image_path = './test_image/id_image.jpg'

# Read the image file and send it as form data
files = {'image': open(image_path, 'rb')}

try:
    # Send POST request
    response = requests.post(url, files=files)

    # Check if the request was successful
    if response.status_code == 200:
        print('Request was successful!')
        # Parse the JSON response
        response_data = response.content
        print('Response Data:', response_data)
    else:
        print('Request failed with status code:', response.status_code)
        print('Response content:', response.text)

except requests.exceptions.RequestException as e:
    print('An error occurred:', e)
```

Run it from the `python/` directory:

```sh
cd python
python check_id_liveness.py
```


## Request license
Feel free to [Contact US](https://www.miniai.live/contact/) to get a trial License. We are 24/7 online on [WhatsApp](https://wa.me/+19162702374).


## Face & IDSDK Online Demo, Resources
<div style="display: flex; justify-content: center; align-items: center;"> 
   <table style="text-align: center;">
      <tr>
         <td style="text-align: center; vertical-align: middle;"><a href="https://github.com/MiniAiLive"><img src="https://miniai.live/wp-content/uploads/2024/10/new_git-1-300x67.png" style="height: 60px; margin-right: 5px;" title="GITHUB"/></a></td> 
         <td style="text-align: center; vertical-align: middle;"><a href="https://huggingface.co/MiniAiLive"><img src="https://miniai.live/wp-content/uploads/2024/10/new_hugging-1-300x67.png" style="height: 60px; margin-right: 5px;" title="HuggingFace"/></a></td> 
         <td style="text-align: center; vertical-align: middle;"><a href="https://demo.miniai.live"><img src="https://miniai.live/wp-content/uploads/2024/10/new_gradio-300x67.png" style="height: 60px; margin-right: 5px;" title="Gradio"/></a></td> 
      </tr> 
      <tr>
         <td style="text-align: center; vertical-align: middle;"><a href="https://docs.miniai.live/"><img src="https://miniai.live/wp-content/uploads/2024/10/a-300x70.png" style="height: 60px; margin-right: 5px;" title="Documentation"/></a></td> 
         <td style="text-align: center; vertical-align: middle;"><a href="https://www.youtube.com/@miniailive"><img src="https://miniai.live/wp-content/uploads/2024/10/Untitled-1-300x70.png" style="height: 60px; margin-right: 5px;" title="Youtube"/></a></td> 
         <td style="text-align: center; vertical-align: middle;"><a href="https://play.google.com/store/apps/dev?id=5831076207730531667"><img src="https://miniai.live/wp-content/uploads/2024/10/googleplay-300x62.png" style="height: 60px; margin-right: 5px;" title="Google Play"/></a></td>
      </tr>
   </table>
</div>

## Our Products

### Face Recognition SDK
| No | Project | Features |
|----|---------|-----------|
| 1 | [FaceRecognition-SDK-Docker](https://github.com/MiniAiLive/FaceRecognition-SDK-Docker) | 1:1 & 1:N Face Matching SDK |
| 2 | [FaceRecognition-SDK-Windows](https://github.com/MiniAiLive/FaceRecognition-SDK-Windows) | 1:1 & 1:N Face Matching SDK |
| 3 | [FaceRecognition-SDK-Linux](https://github.com/MiniAiLive/FaceRecognition-SDK-Linux) | 1:1 & 1:N Face Matching SDK |
| 4 | [FaceRecognition-LivenessDetection-SDK-Android](https://github.com/MiniAiLive/FaceRecognition-LivenessDetection-SDK-Android) | 1:1 & 1:N Face Matching, 2D & 3D Face Passive Liveness Detection SDK |
| 5 | [FaceRecognition-LivenessDetection-SDK-iOS](https://github.com/MiniAiLive/FaceRecognition-LivenessDetection-SDK-iOS) | 1:1 & 1:N Face Matching, 2D & 3D Face Passive Liveness Detection SDK |
| 6 | [FaceRecognition-LivenessDetection-SDK-CPP](https://github.com/MiniAiLive/FaceRecognition-LivenessDetection-SDK-CPP) | 1:1 & 1:N Face Matching, 2D & 3D Face Passive Liveness Detection SDK |
| 7 | [FaceMatching-SDK-Android](https://github.com/MiniAiLive/FaceMatching-SDK-Android) | 1:1 Face Matching SDK |
| 8 | [FaceAttributes-SDK-Android](https://github.com/MiniAiLive/FaceAttributes-SDK-Android) | Face Attributes, Age & Gender Estimation SDK |

### Face Liveness Detection SDK
| No | Project | Features |
|----|---------|-----------|
| 1 | [FaceLivenessDetection-SDK-Docker](https://github.com/MiniAiLive/FaceLivenessDetection-SDK-Docker) | 2D & 3D Face Passive Liveness Detection SDK |
| 2 | [FaceLivenessDetection-SDK-Windows](https://github.com/MiniAiLive/FaceLivenessDetection-SDK-Windows) | 2D & 3D Face Passive Liveness Detection SDK |
| 3 | [FaceLivenessDetection-SDK-Linux](https://github.com/MiniAiLive/FaceLivenessDetection-SDK-Linux) | 2D & 3D Face Passive Liveness Detection SDK |
| 4 | [FaceLivenessDetection-SDK-Android](https://github.com/MiniAiLive/FaceLivenessDetection-SDK-Android) | 2D & 3D Face Passive Liveness Detection SDK |
| 5 | [FaceLivenessDetection-SDK-iOS](https://github.com/MiniAiLive/FaceLivenessDetection-SDK-iOS) | 2D & 3D Face Passive Liveness Detection SDK |

### ID Document Recognition SDK
| No | Project | Features |
|----|---------|-----------|
| 1 | [ID-DocumentRecognition-SDK-Docker](https://github.com/MiniAiLive/ID-DocumentRecognition-SDK-Docker) | ID Document, Passport, Driver License, Credit Card, MRZ Recognition SDK |
| 2 | [ID-DocumentRecognition-SDK-Windows](https://github.com/MiniAiLive/ID-DocumentRecognition-SDK-Windows) | ID Document, Passport, Driver License, Credit Card, MRZ Recognition SDK |
| 3 | [ID-DocumentRecognition-SDK-Linux](https://github.com/MiniAiLive/ID-DocumentRecognition-SDK-Linux) | ID Document, Passport, Driver License, Credit Card, MRZ Recognition SDK |
| 4 | [ID-DocumentRecognition-SDK-Android](https://github.com/MiniAiLive/ID-DocumentRecognition-SDK-Android) | ID Document, Passport, Driver License, Credit Card, MRZ Recognition SDK |

### ID Document Liveness Detection SDK
| No | Project | Features |
|----|---------|-----------|
| 1 | [ID-DocumentLivenessDetection-SDK-Docker](https://github.com/MiniAiLive/ID-DocumentLivenessDetection-SDK-Docker) | ID Document Liveness Detection SDK |
| 2 | [ID-DocumentLivenessDetection-SDK-Windows](https://github.com/MiniAiLive/ID-DocumentLivenessDetection-SDK-Windows) | ID Document Liveness Detection SDK |
| 3 | [ID-DocumentLivenessDetection-SDK-Linux](https://github.com/MiniAiLive/ID-DocumentLivenessDetection-SDK-Linux) | ID Document Liveness Detection SDK |

### Web & Desktop Demo
| No | Project | Features |
|----|---------|-----------|
| 1 | [FaceRecognition-IDRecognition-Playground-Next.JS](https://github.com/MiniAiLive/FaceRecognition-IDRecognition-Playground-Next.JS) | FaceSDK & IDSDK Playground |
| 2 | [FaceCapture-LivenessDetection-Next.JS](https://github.com/MiniAiLive/FaceCapture-LivenessDetection-Next.JS) | Face Capture, Face LivenessDetection, Face Attributes |
| 3 | [FaceMatching-Windows-App](https://github.com/MiniAiLive/FaceMatching-Windows-App) | 1:1 Face Matching Windows Demo Application |

## About MiniAiLive
[MiniAiLive](https://www.miniai.live/) is a leading AI solutions company specializing in computer vision and machine learning technologies. We provide cutting-edge solutions for various industries, leveraging the power of AI to drive innovation and efficiency.

## Contact US
For any inquiries or questions, please contact us on [WhatsApp](https://wa.me/+15168245948).

<p align="center">
<a target="_blank" href="https://t.me/Contact_MiniAiLive"><img src="https://img.shields.io/badge/telegram-@MiniAiLive-blue.svg?logo=telegram" alt="www.miniai.live"></a>&emsp;
<a target="_blank" href="https://wa.me/+15168245948"><img src="https://img.shields.io/badge/whatsapp-MiniAiLive-blue.svg?logo=whatsapp" alt="www.miniai.live"></a>&emsp;
</p>
