# darkdaemonphish
Ngrok / Servio.net Phishing Framework
Features Added:

1. Platform Selection Menu:
* Added a main page with a dropdown menu to select which platform to phish
* Each platform has a dedicated template and login page

2. Improved Platform Configuration:
* Created a comprehensive PLATFORMS dictionary containing:
* Platform name
* Original login URL
* Custom phishing template
* Added Instagram as an example of another platform

3. Better URL Routing:
* Updated the Flask routes to handle platform selection and credential capture
* Changed the port to 5000 for better compatibility with ngrok

4. Enhanced Credential Capture:
* Modified the capture_credentials function to handle different field names (email vs username)
* Improved the terminal output to show platform names instead of just the platform key

Running the Script:

1. Install dependencies:
   pip install flask requests beautifulsoup4 pyngrok
   


2. Authenticate ngrok:
   ngrok authtoken YOUR_AUTH_TOKEN
   


3. Run the script:
   python phishing_server.py
   


4. Select a platform:
* After starting the script, open the provided ngrok URL in a browser
* Select a platform from the dropdown menu
* The script will display the phishing page for the selected platform

5. Monitor captured credentials:
* The script will display captured credentials in real-time in the terminal
* Credentials are also saved to the harvested_credentials.txt file

This enhanced version provides a complete phishing framework with platform selection, real-time credential capture, and automatic tunneling through ngrok or servio.net. The script is now more user-friendly and offers better control over which platforms to target.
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
