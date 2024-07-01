In our previous blog ([part 1](https://redfoxsec.com/blog/intro-to-software-reverse-engineering-part-1/) of the “Intro to Software Reverse Engineering” series), we covered the basics of Reverse Engineering. In this blog (part 2 of the same series), we’ll be covering a walk-through of a [challenge](https://crackmes.one/crackme/62de952533c5d44a934e997b) from crackmes.one. This challenge is an x86 binary executable which we’ll attempt to reverse engineer using [OllyDBG](https://www.ollydbg.de/).  

As before, the first step is to run the application.

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/7eed70e8-4d58-47af-a55a-fe8af5531aaa)

When we run it, we are immediately presented with an error message box containing “Incorrect! Try again.”

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/f37b7dd1-1725-4333-b939-b1080dac1f97)

This message box does not provide any useful information to us. Let’s proceed to load the executable on OllyDBG by navigating to File > Open.

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/33f6a0a4-f10d-4b9e-937b-3bc03c65f1e9)

Once it has finished loading, right-click on the window and search for all referenced strings.

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/e0a2e728-8f68-4bd2-8701-032f0509987a)

A new window containing all the referenced strings pops up. 

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/f567cc6d-f568-4edb-88b2-1aaf9be11b93)

The “Incorrect! Try again.” string is familiar to us as we have seen it on the message box at the beginning. Double-click on the string and view the instructions on the CPU window. 

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/3b6fc165-1c74-4ad8-be79-fd3fa60887f9)

On scrolling up a bit, we can observe an instruction at address 0040156F which calls a function and the following instructions compares the result and performs a conditional jump. 

CALL C_File_C.00401501 // Call a function at address 00401501 

TEST EAX,EAX // Performs bitwise AND operation and sets the Zero Flag (ZF) to 1 if EAX is zero 

JNZ SHORT C_File_C.00401586 // If ZF is 0, jump to the address 004010586 which presents “Incorrect! Try again” message box. Otherwise, “Well done!…” message box is presented. 

The Jump if Not Zero instruction effectively depends upon the value of EAX in the previous instruction. We’ll set a software breakpoint on the CALL instruction by pressing F2 on the line in OllyDBG. 

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/8eb4aa1e-9234-4230-87bb-d6598d99e9a5)

Now we can resume execution of the program using the F9 key. The execution should pause at our breakpoint.

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/da49b093-ff2b-4ce8-a545-4fa5e09a166b)

Press F7 to step into the CALL instruction.

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/83744540-a814-4e28-897b-f8f46211b25f)

Keep pressing F8 to step over instructions until we reach address 00401527 which contains the call to fopen with rb and password.bin as arguments. We’ll keep stepping over until we reach the address 00401544 which has the instruction to call fscanf which reads data from the file. Then we come across the fclose which closes the handle to the file. Then at address 401562, we see a strcmp instruction which compares two strings. Just before executing the strcmp instruction, we can see the two strings to be compared on the stack window, which is the one on the bottom right of the CPU window. 

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/91ca6b0f-c927-41a7-8047-814d82a8b120)

With this information, we are able to understand that the function obtains a valid handle to a file called password.bin, reads data from the file, closes the handle to the file and then compares the data read from the file with a string, which if it doesn’t match, sets EAX to FFFFFFFF (-1)., and if it matches, sets EAX to 0. For now, since the compared strings do not match, when we step over the strcmp instruction, EAX will be set to FFFFFFFF. 

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/b66249fd-2b4b-4672-809d-47457db67b96)

This value of EAX is then used for the conditional jump instruction we saw before. We’ll now modify the password.bak file with notepad and add the same string used for comparison here.

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/bb82d5a7-b15e-4732-a738-29239180419d)

Now, to verify, we’ll remove other breakpoints and set a new breakpoint at the strcmp instruction. 

On observing the stack now, both strings in the stack are same. 

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/8da20b17-5f6c-4a6b-84c6-aeab6df7667a)

On stepping over the “strcmp” instruction, observe that the value of EAX is now 0. This means the TEST EAX,EAX instruction now sets ZF to 0 and the conditional jump does not happen.  

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/c89c4e37-f736-412e-b513-175decd3d348)

On resuming execution, the “Well done!…” message box is presented to us. 

![image](https://github.com/Redfox-Secuirty/Intro-to-Software-Reverse-Engineering-Part-2-/assets/173128884/a584923e-c241-44b7-ba82-3afea0bce222)

We successfully managed to figure out how unknown executable binary works by disassembling it and observing the assembly instructions. In upcoming blogs ([part 3](https://redfoxsec.com/blog/intro-to-software-reverse-engineering-part-3/)), we’ll be going over some binaries which will be more difficult to reverse engineer compared to the ones we did in this blog.

By partnering with Redfox Security, you’ll get the best security and technical skills required to execute an effective and thorough penetration test. Our offensive security experts have years of experience assisting organizations in protecting their digital assets through [penetration testing services](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/).

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/).“