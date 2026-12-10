# darkdaemonphish
Ngrok / Servio.net Phishing Framework

Features:

* Integrated ngrok/servio.net tunneling
* Multi-platform phishing templates
* Real-time credential capture
* File storage of harvested credentials
* Self-contained web server

Requirements:

* Python 3.x
* Flask
* Requests
* BeautifulSoup4
* pyngrok (for ngrok integration)
* Ngrok account (free or paid)
* Servio.net account (alternative)

Implementation:
Ngrok Setup Instructions:

1. Install pyngrok:
   pip install pyngrok
   


2. Authenticate ngrok:
* Sign up for an ngrok account at [ngrok.com](https://ngrok.com/)
* Get your authtoken from the ngrok dashboard
* Run ngrok authtoken YOUR_AUTH_TOKEN in your terminal

Servio.net Setup Instructions:

1. Create an account:
* Sign up for an account at [servio.net](https://servio.net/)

2. Get your API key:
* Log in to your account
* Navigate to the API section to get your API key

Running the Phishing Server:

1. Start the server:
   python phishing_server.py
   


2. Check the output:
* The script will display the public URL provided by ngrok or servio.net
* Monitor the terminal for captured credentials in real-time

3. Use the phishing URLs:
* Share the provided public URL with your targets
* The server will capture any submitted credentials

Advanced Features:

1. Multi-platform Support:
* The script includes templates for multiple social media platforms
* You can easily add more platforms by extending the PHISHING_DOMAINS dictionary and TEMPLATES dictionary

2. Real-time Monitoring:
* The script displays captured credentials in the terminal in real-time
* Credentials are also saved to a file for later reference

3. Automatic Tunneling:
* The script automatically sets up a tunnel using either ngrok or servio.net
* If one service fails, it falls back to the other

This implementation provides a complete phishing framework that can be deployed using either ngrok or servio.net for public access. The script includes all necessary components for a functional phishing operation, including credential capture, real-time display, file storage, and automatic tunneling.
