In this lab we determined the 2 versions exposed by cupcake using "nmap -sV 10.0.5.23". the -sV extension shows the specific version of ports 22 and 80, which are ssh and apache. 

For the nmaptocsv part, we had to download *pipx* to run **pipx install nmaptocsv** because it wouldn't download otherwise. I then ran the command **sudo nmap 10.0.5.23 -sV -F -sT > top100.txt** to go through the first 100 open ports of 10.0.5.23 and store them in a textfile, with the versions, services, and protocols of each port.
<img width="587" height="54" alt="Screenshot 2025-09-22 151445" src="https://github.com/user-attachments/assets/c8c42ff3-fcbe-4a10-9e8d-76cf9effcb0a" />
 I then ran **nmaptocsv -i top100.txt -d ","** to separate each piece of data in the top100.txt file by a comma,
<img width="587" height="54" alt="Screenshot 2025-09-22 151445" src="https://github.com/user-attachments/assets/c8c42ff3-fcbe-4a10-9e8d-76cf9effcb0a" /> 

to which I then copied into a google spreadsheet
<img width="587" height="54" alt="Screenshot 2025-09-22 151445" src="https://github.com/user-attachments/assets/c8c42ff3-fcbe-4a10-9e8d-76cf9effcb0a" />
<img width="804" height="132" alt="Screenshot 2025-09-22 151507" src="https://github.com/user-attachments/assets/d02c59ba-9e0e-4dd8-a0d8-aeb13245fcf8" />
<img width="757" height="141" alt="Screenshot 2025-09-22 151702" src="https://github.com/user-attachments/assets/f35eb88d-3892-4dec-b29a-91a0cf1b0ff9" />
