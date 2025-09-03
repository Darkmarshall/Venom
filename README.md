==============================
 Venon - Metasploit Helper Tool
==============================

Author : Marshall  
Channel : https://t.me/Marshlyte  

--------------------------------
📌 About
--------------------------------
Venon is a Bash-based helper script designed to simplify payload generation 
and handler configuration using the Metasploit Framework in Termux.  

It provides:
- Automatic Metasploit detection and installation (if missing).  
- Easy prompts for configuring LHOST, LPORT, and payload names.  
- Automated payload generation (Windows reverse_tcp).  
- Auto-creation of a resource script (handler.rc) to quickly launch multi/handler.  

--------------------------------
⚙️ Usage
--------------------------------
1. Clone or download this script:
   ```bash
   git clone <your-repo-link>
   cd Venom
   chmod +x venon.sh
   bash venom.sh
     or 
  ./venom.sh
