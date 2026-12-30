<p align="center">
<img src="https://typingsvg.vercel.app/api/svg?lines=%5B%7B%22text%22%3A%22Responsible%20Disclosure%22%2C%22color%22%3A%22%23FFD700%22%2C%22typingSpeed%22%3A0.04%2C%22deleteSpeed%22%3A0.07%7D%5D&font=JetBrains%20Mono&backgroundColor=%23000000&width=900&height=200&pause=3500&repeat=true&center=true&vCenter=true&border=false&cursorStyle=straight&fontWeight=600&backgroundOpacity=1">
</p>

---

<p align="center">
   A collection of responsibly disclosed vulnerabilities and security flaws I discovered. All entries are sanitized and focus on impact, responsible reporting, and remediation.
</p>

---

## Entry 1
- **Organization:** Physics Wallah 
- **Vulnerability / Flaw:** Excessive data exposure via misconfigured API endpoint 
- **Severity:** Low 
- **Discovered:** December 21, 2026 
- **Reported:** December 23, 2026 
-**Status:** Fixed (no formal acknowledgment received) 

### Summary
The API endpoint responsible for delivering leaderboard data for live classes included students registered mobile numbers in its JSON response. Inspecting network traffic in browser Developer Tools exposed those fields directly to the client.

<p align="center">    
   <img src="flaw.png" height="400" width="500"> 
</p>

### Impact
Exposed personal contact information (student mobile numbers) in client side response, creating potential privacy, spam, or social engineering risk.

### Remediation
The issue was resolved after reporting, removing the sensitive mobile number field from the leaderboard response but no formal acknowledgement was received.
