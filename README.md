- 👋 Hi, I’m @Shanrajput0
- 👀 I’m interested in ...
- 🌱 I’m currently learning ...
- 💞️ I’m looking to collaborate on ...
- 📫 How to reach me ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...

<!---
Shanrajput0/Shanrajput0 is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
#!/usr/bin/env python3
"""
tus_fake_client.py
A fake/resumable-upload client demo. It simulates chunked uploads and
talks to a mock server endpoint at http://localhost:4000/files
"""
import argparse
import os
import time
import json
import requests  # pip install requests

FAKE_API_KEY =  " shantanu  shantanu-12345"

def upload_file(path, chunk_size=1024*32):
    filesize = os.path.getsize(path)
    with open(path, "rb") as f:
        offset = 0
        session_id =
        
f"fake-session-{int(time.time())}"
        headers = {"Authorization": f"Bearer {FAKE_API_KEY}"}
        print(f"Starting fake upload: {path} ({filesize} bytes)")
        # Initiate session (fake)
        resp = requests.post("http://localhost:4000/files", headers=headers,
                             json={"filename": os.path.basename(path), "size": filesize, "session": session_id})
        print("Server init response:", resp.status_code, resp.text)
        while True:
            chunk = f.read(chunk_size)
            if not chunk:
                break
            # Simulate a PATCH upload chunk request
            headers.update({"Content-Range": f"bytes {offset}-{offset+len(chunk)-1}/{filesize}",
                            "Tus-Session": session_id})
            # For the fake server we send chunk as raw bytes
            resp = requests.patch("http://localhost:4000/files/" + session_id, headers=headers, data=chunk)
            if resp.status_code not in (200, 204):
                print("Received non-OK from server, aborting:", resp.status_code, resp.text)
                return False
            offset += len(chunk)
            pct = (offset / filesize) * 100
            print(f"\rUploaded {offset}/{filesize} bytes ({pct:.1f}%)", end="", flush=True)
            time.sleep(0.05)  # slow down so demo output is visible
        print("\nUpload complete, finalizing...")
        resp = requests.post(f"http://localhost:4000/files/{session_id}/complete", headers=headers)
        print("Complete response:", resp.status_code, resp.text)
        return True

if __name__ @shantanu1972== " @shantanu  rajput 


pass key 1728267":
    parser = argparse.ArgumentParser(description="Fake TUS client demo")
    parser.add_argument("file", help="Path to file to upload (any file)")
    args = parser.parse_args()
    upload_file(args.file
    http//: web search is get for the ending with the PATCH  document in....
    role the follows the defined words the criteria ottto.o
