# Application-Design-Flaws-THM-Room
OWASP Top 10 2025 categories that are related to failures in architecture and system design


AS02:Security Misconfigurations
Summary: Security misconfigurations happen when systems, servers, or applications are deployed with unsafe defaults, incomplete settings, or exposed services. These are not code bugs but mistakes in how the environment, software, or network is set up. They create easy entry points for attackers.


Challenge: It appears that a developers left too many traces in their User Management APIs. (Locate the flag)
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/79b6a2a3-d023-4861-a0b4-c589ace6d065" />
step 1: tried gobuster to enumerate directories, dead end.
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/a81655eb-ed0a-4763-bfee-b72eb2a47b6f" />
Get request to retrieve user informations GET /api/user/<user_id> / from the Example /api/user/123 returns user information for user_123 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/ef5ef3f9-2544-4856-9644-a44427946eb3" />
from the home screen, "User ID must be numeric" tried multiple numbers combination and still returns simple user information


looking through the common misconfiguration pattern then saw this 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/a3ffc368-658b-416d-bce4-c94e69b43258" />

then i tried to trigger an error message by entry non entirely numeric User ID(/api/user/123ABC) and behold there is my Flag 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/94871671-495a-44c2-891d-2238e0417fdb" />


AS03: Software Supply Chain Failures


Summary: Software supply chain failures happen when applications rely on components, libraries, services, or models that are compromised, outdated, or improperly verified. These weaknesses are not inherent in your code, but rather in the software and tools you depend on. Attackers exploit these weak links to inject malicious code, bypass security, or steal sensitive data.

Challenge: The code is outdated and imports an old lib/vulnerable_utils.py component. Can you debug it? (code was provided in this task, Locate the flag.)
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/cafdc992-27aa-49bd-b6fa-1b5f0d77c190" />
Steps: request /api/process Method not allowed, 🤔 GET request /api/health returns current health status of he API service.
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/80a54027-d1e9-451e-a34d-770338cd3ad3" />

Since for the api processes we need to POST request i needed burp for this, so i had to intercept the GET request and change it to a POST request but still nothing "error"
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/552aff51-6333-4111-87c9-2af1eaf8e466" />

the Error message from Burp was also leaving a hint that i have to update content-type to application/json did that but still nothing.
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/18760405-e9a9-4950-88a5-ccebcdd23ef2" />
my bad, no json object, it needed a json payload with data parameter, status : success but still couldn't get my flag 😴 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/f772f6de-5cf6-4fdc-a0ea-104491e7c2c9" />
nothing in the page source, then finally remembered to read through the code that was provided with the task 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/de398167-e49d-4ab5-bb06-c08d65a1b789" />
debug should be the value of data for our json payload, "data":"debug"
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/48faf208-e238-4718-be2b-069eac2a0f6a" />
et voila! the flag, everything was sitting easy on the code if i have read that from the start. 😔, another easy way was just to INSPECT PAGE of the first GET request /api/process, go to network and header, change request to POST, set Content-type to application/json and update our payload 🤦‍♂️ 



AS04: Cryptographic Failures

Summary: Cryptographic failures happen when encryption is used incorrectly or not at all. This includes weak algorithms, hard-coded keys, poor key handling, or unencrypted sensitive data. These flaws let attackers access information that should be private.

Challenge: Navigate to <LINK> Can you find the key to decrypt the file? 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/de8ba7dc-e2d8-4a3f-8323-3f0de1a07f43" />
Steps: And yeah first thing i was gon do Inspect page 😊, View page source. and there was a thread, page was calling a js script(decrypt.js)
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/a102c100-e186-4518-803f-c2a8f374fa04" />
view page source and proceed to view the JavaScript which contained all the encryption's details and secret key 🔑 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/7df3d27a-d8b1-4879-a5c9-1dee99beca52" />
then proceed to CyberChef to decrypt the file, this was very tricky, even with all the details still took lots of time and research to finally decrypt, yeah the secret key was there, and since encryption mode was ECB it was definately AES decrypt, but what are the parameters, and also the regex returned in the script was giving from base64 and finally cracked.
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/09f74454-196b-42ea-bc35-d22ecf2e83de" />
Your Flag 


AS06: Insecure Design

Summary: Insecure design happens when flawed logic or architecture is built into a system from the start. These flaws stem from skipped threat modelling, no design requirements or reviews, or accidental errors.


Challenge: Navigate to <link>. Have they assumed that only mobile devices can access it? (locate the flag)
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/6ec04c17-7652-401a-a4f3-ceddc7f44529" />
Steps: Like always, Inspect Page, view source code, but both had nothing, Download Mobile App Button was a dead end.

tried gobuster to enumerate directories, it returned nothing. then got a hint from the note 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/3cf9d577-6cb6-449a-a3dc-c658c47a686d" />
then tried to gobust again adding /api to my link, and it finds me a users directory 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/77f79f31-92eb-472e-bad8-239c92effac0" />
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/afca9dc6-e105-440e-9dbb-71599471c7a0" />
still not the flag, 
proceed to admin, still no flag, user1, user2 nothing 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/e69dac3a-4f56-49d8-8709-2e3253f9aa1c" />
at this point gobuster wasn't giving me anything, i conceded to trying every word that seems like a hint to manually get a directory,/api/downloads/, /api/securechat/, /api/mobile so on until /api/messages/ which returned a directory 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/c26cfc1e-b8a9-41fc-b6ca-77888c5e3ec9" />
and the messages directory contain messages from all the users 
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/dd3fff0d-4e89-4624-a355-9154030b7251" />
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/b75f9d85-9f64-4098-94fa-bf8cea77fdfd" />
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/13751fc6-8e0c-4180-a749-dae6902b9822" />
and offcourse the admin panel contained the THM flag 

<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/da6e8cec-611c-457a-9ef2-c212e8363e08" />
<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/8d770c66-e2d5-438f-b661-04629a865c62" />



Conclussion:This room proves that security issues like AS02, AS03, AS04, and AS06 aren't just random tech glitches—they all stem from the exact same root cause: weak foundations.

The big takeaway here is that you can’t just slap security onto a project at the very end and expect it to work. We have to stop relying on reactive patches and start building security into our designs from day one. To get it right, teams need to focus on four basics:

Clear Goals: Figure out your security needs before you start building.

Smart Threat Modeling: Be realistic about how hackers might attack.

Good Hygiene: Keep your settings locked down and vet your third-party code.

Strong Crypto: Use solid, up-to-date encryption standards.

By shifting our focus from fixing broken things later to building them right the first time, we can stop these major security risks before they ever become a problem.


























