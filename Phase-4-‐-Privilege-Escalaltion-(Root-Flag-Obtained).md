Don't give up yet. There's one more flag for you to get. 
Since we're the user "www-data" let's see what commands we can run:

<img width="532" height="254" alt="image" src="https://github.com/user-attachments/assets/9c924277-9c4c-4fc1-aa64-7b586a19e45b" />

Looks like it s Maria DB. But what's this? We can run it with... root privileges? This doesn't seem right. I am just as confused as you probably are.

But let's see what kind of file this /opt/backup/DbMaria is first:
<img width="556" height="152" alt="image" src="https://github.com/user-attachments/assets/70f16df4-d493-4381-b8a4-e72f0839b197" />

This is interesting. It's an executable file. 

OOH! See that **setuid ELF 64-bit** in the results? This implies the binary runs with the owner's privileges regardless of who executes it. I guess that explains that mystery. But what exactly is it doing as its being executed?

I used the strace command to figure that out:
<img width="615" height="379" alt="image" src="https://github.com/user-attachments/assets/38c85ace-4fd2-4c27-82ca-bf4dd69a82b7" />

Aha! See that line? The one where it say "execve("/bin/sh", ["sh, "-c", "mariadb-dump --socket=/run/mysql" ...],...)"?

The binary is executing the shell, calling mariadb-dump **WITHOUT AN ABSOLUTE PATH**
Ladies and gentlemen, this is vulnerable to **PATH Hijacking!!!**

So we have our big lead. Now let's bring home the flag.
Next thing you're gonna wanna do is create a malicious mariadb-dump in the /tmp directory.

Of course, since it's a script, it needs to be made into an executable.

Then alter the path of the mariadb-dump to the malicious one in the /tmp directory.

And Finally, issue the command (you can use any argument after, the point is, the script will run regardless):

<img width="592" height="385" alt="image" src="https://github.com/user-attachments/assets/8184b7cc-9892-4e43-8046-5bdac5bae0d7" />

Congratulations. You're now the root user!

BUT... we are NOT done yet. ALMOST! You'll notice pretty quickly how your commands will simply echo back to you and not produce any output. This is what we call a Blind Root Shell. You're so close... but oh so far. So now what?

Well, here's an idea. What if you started another listener from WITHIN the Blind Root Shell into another terminal? It's similar to how you ran the PHP reverse shell script before, but this time you're using bash (command to do so is in the previous image).

<img width="425" height="299" alt="image" src="https://github.com/user-attachments/assets/315202a1-a6a8-4b3b-bb63-15ac05c99f36" />

And now you're out of the Blind Root Shell. Horray! Now you can head to the root directory without any issues and earn you root flag



