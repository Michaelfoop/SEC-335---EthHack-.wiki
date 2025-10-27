hello

I followed this tutorial with some fixes to it that I found myself (perplexity)

It didn't fully work for me but I found some fixes for myself
https://medium.com/@hackmyth24/fixing-weevely-on-kali-linux-python-3-13-complete-guide-d3c76ddd476d 

you only need to go up to number 6 <br>

****

<img width="707" height="352" alt="image" src="https://github.com/user-attachments/assets/29cb2ef3-54b0-4320-bfc8-f0c2c6afeb39" />

For this one, if you dont know what ur user and group are, use command **id** and replace both kali and kali with that (im referring to the kali:kali part)

<br>

****

and then it worked yay

****

<img width="1057" height="348" alt="image" src="https://github.com/user-attachments/assets/1dfd26bb-c8c3-4298-bea3-6629d8a95153" />

this one didn't work because of **externally-managed-environment** or whatever so I used a different command instead: <br>

*sudo chown -R chown champuser:champuser /opt/weevely/.venv* <br>
(don't forget the -R)<br>
<br>
*sudo /opt/weevely/.venv/bin/pip install mako pyyaml PySocks python-dateutil telnetlib3 setuptools prettytable*

****

<img width="1110" height="447" alt="image" src="https://github.com/user-attachments/assets/6b790f86-0571-4402-baca-527f8a252293" />

This one didn't work because of denied permissions or whatever so I popped this command below before doing the echo one:

*sudo chown -R chown champuser:champuser /opt/weevely/.venv* <br>
(don't forget the -R)<br>
<br>
