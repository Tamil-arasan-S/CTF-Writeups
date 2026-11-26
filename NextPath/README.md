<img width="1582" height="746" alt="image" src="https://github.com/user-attachments/assets/d7034c8d-e2c7-4f9a-81f3-47678e840318" />

# Challenge Description
       Find the next path in your career or even some vulnerabilities along the way. Anyway, good luck on your travels!

## My thoughts
 At first i thought it would be an easy exploit that would be available in online, but later when i surfed online it seems to have 30+ vulnerabality in that specfic version and got screwed up. Can't find a single writeup on this and got messed up. Actually there was a writeup that seems illogical at first and ignored that and later i found the flag in the same way as it was in the writeup i ignored at first😪 Let's get straight into the solution, I'll be covering all the steps that took me to the flag instead of direct solution.

### Step 1:Initial Reconnaisance
 The first impression on the site seems to have to no interaction with backendd and it's a static one...
 <img width="1917" height="442" alt="image" src="https://github.com/user-attachments/assets/cd440e0b-9788-409d-80de-969631cce553" />
So, then tried to curl and searched for versions and there we go,

`curl -I <IP:PORT>`
<img width="330" height="136" alt="image" src="https://github.com/user-attachments/assets/246262f9-278e-4e16-9744-ee1f2eeb97d4" />

It didn't revelead the version number, so used the wappalyzer to get the exact version and concluded that this site is vulnerable.
<img width="618" height="565" alt="image" src="https://github.com/user-attachments/assets/5baf08ed-377e-4f3a-8de7-9954e15d0ab9" />

<img width="836" height="145" alt="image" src="https://github.com/user-attachments/assets/c2e2f9f5-04df-4a56-a185-755c45148d3b" />

Also while analysing the zip file, the `/app/pages/api/team.js` has a defense code for LFI, that can be bypassed.
<img width="1392" height="883" alt="image" src="https://github.com/user-attachments/assets/9acdf6cb-c2cd-43ee-8525-b65221d976a5" />


### Step 2:Identifying the Vulnerability
- At first i tired to figure out the straight forward exploit code from the internet, but to my skills i can't get the right one and decided to try on my own
- As the site seems no static, bruteforced to check wheather is there any endpoints to proceed, but it didn't gave any valid results.
- Then intercepted the request in the burpsuite and got the know about the `/api/team?id=`
  <img width="771" height="110" alt="image" src="https://github.com/user-attachments/assets/7bfdaa10-ab75-4e4f-8f2d-0e1a193f844c" />
- So this must the attacking vector that is vulnerable to LFI.
- The direct attempt returned Invalid format, as the "..", "/" are blacklisted.
<img width="1637" height="251" alt="image" src="https://github.com/user-attachments/assets/f1a4fcc0-abcd-464c-90ae-ec4405af8602" />

### Step 3:Crafting the payload
- Tried the encoded LFI's like `%252e%252e%252fetc%252fpasswd%00`,`%252e%252e%252fetc%252fpasswd`,`data://text/plain;base64,PD9waHAgc3lzdGVtKCRfR0VUWydjbWQnXSk7ZWNobyAnU2hlbGwgZG9uZSAhJzsgPz4=`, but all them resulted in failure.
- Then by searching online, thought of using another id parameter to bypass the initial sanitization for the id paramter and to return to the next line and at the same line through the `Carriage Return` and `LineFeed` concepts.
- Carriage return : \r (or) %0D
- Line Feed : \n (or) %0A
- With these knowledge tried to get read the passwd file, but that was detected.
  <img width="1917" height="577" alt="image" src="https://github.com/user-attachments/assets/eee9a570-2322-4488-bbab-86fc8d885d45" />
  <img width="1917" height="311" alt="image" src="https://github.com/user-attachments/assets/6e5bfc46-d963-4b1d-913f-eb52eea62b26" />
- As the .png is getting added to the passwd, thought of redirecting to 1, as it will automatically append .png and return 1.png, but it didn't.
- So there must be something else to bypass this...

### Step 4:The Exploitation🔥
- While added many `../../../`, this returned `Error: EISDIR: illegal operation on a directory, read`, which means...
 <img width="858" height="175" alt="image" src="https://github.com/user-attachments/assets/cbf95a39-ba7e-42c1-bb15-499b8b676b4c" />
 <img width="1756" height="308" alt="image" src="https://github.com/user-attachments/assets/fb0cb18d-d467-4c4b-a318-0836f7cd7520" />
- So i started to reduce the forward slash and it returned another error, which means that file is not found
  <img width="1916" height="217" alt="image" src="https://github.com/user-attachments/assets/e8375a65-3942-4f89-bfeb-dcf44380f3b5" />
- So when the error says that the file is not found, then it means that the payload works and the correct number of forward slash returns the desired output.
  <img width="1787" height="563" alt="image" src="https://github.com/user-attachments/assets/dfd02922-6c8c-4f12-908a-085ba3d66991" />
- There we got, we got the `etc/passwd` file and it worked, then tried to retireve the flag directly but it returned the permission denied error.
  <img width="1917" height="398" alt="image" src="https://github.com/user-attachments/assets/23c8c947-1dc1-4727-bd4e-cc7ada626cb9" />


### Step 5: Post Exploitaion
- To retrieve the flag, the concept of Internals of Linux and the processors/threads concept should be understood before proceeding.
  <img width="917" height="340" alt="image" src="https://github.com/user-attachments/assets/3801e5b3-9ad3-4fb3-9afd-f4a9b495c0ed" />
  <img width="488" height="547" alt="image" src="https://github.com/user-attachments/assets/c04c24d5-2abc-44b6-b13a-a5babb916817" />


- So the path `/proc/1/task/11/root/flag.txt` returns the flag that is needed when the correct number of forward slashes are added to reach the correct folder to read the flag.
<img width="1917" height="432" alt="image" src="https://github.com/user-attachments/assets/eb1c482c-189b-4f18-a795-3accf49a313b" />





