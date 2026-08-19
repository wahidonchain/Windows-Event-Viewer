<p align="center">
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/headers/windows.jpg" alt="Windows 11"/>
</p>

<h1>Windows 11 Inside VirtualBox 🪟 - Event Viewer</h1>
Event Viewer is where Windows records what happened, and it is usually the first place to look when something has gone wrong. This lab covers the layout, the different log types, filtering the noise down to what matters, and subscriptions for pulling logs from other machines. <br /> (Link Back to Main Project Contents Page is at the Bottom of this Repo)

<h2>What Event Viewer Is For</h2>

Windows logs a great deal — application events, informational messages, warnings, errors and critical errors. Developers use it for debugging, administrators use it for auditing, and support uses it to find out what actually happened when a user says "it just stopped working".

**The main obstacle is volume.** The logs are extremely verbose, and a healthy machine still generates hundreds of warnings and errors that mean nothing. Filtering is not a nice-to-have here — without it the useful entry is buried under thousands of harmless ones.

<h2>Environments and Technologies Used</h2>

- Lenovo IdeaPad 5 Pro 16" AMD Ryzen 7, 16GB RAM
- Oracle VirtualBox
- Windows 11 Enterprise Evaluation
- Event Viewer (eventvwr.msc)

<h2>Operating Systems Used</h2>

- Local Windows 11 Home
- Windows 11 Enterprise Evaluation (Virtual Machine)

<h2>List of Prerequisites</h2>

- A working Windows 11 virtual machine
- Administrator access to see all log types

<h2>Installation, Setup, Resource Setup, Executing Functions</h2>

1. The Event Viewer main window.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__4.-EVENT-VIEWER__1.-Event-Viewer-Window-%28SEE-STEPS%29.jpg" alt="The Event Viewer main window"/>
</p>
<br />

2. The interface layout — navigation tree on the left, events in the centre, actions on the right. Selecting an event shows its full detail below, including the event ID and source, which are what you actually search on when investigating something.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__4.-EVENT-VIEWER__2.-Explain-UI-and-how-to-see-further-log-details.jpg" alt="Event Viewer interface and event detail pane"/>
</p>
<br />

3. The log types under Windows Logs — Application, Security, Setup, System and Forwarded Events. This is also where the verbosity becomes obvious, and where the case for filtering makes itself.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__4.-EVENT-VIEWER__3.-SEE-STEP-3.jpg" alt="The Windows Logs categories"/>
</p>
<br />

4. Filtered to critical, error and warning only, with an error log opened. Cutting out informational events immediately reduces the list to something readable — and in practice this is the first thing to do rather than scrolling.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__4.-EVENT-VIEWER__4.-Filtered-By-Critical-Error-and-Warning%2C-Opened-Error-Log-%28See-STEP-4%29.jpg" alt="Filtering the log by severity and opening an error"/>
</p>
<br />

5. Subscriptions, which allow the logs of other remotely connected computers to be viewed from this console. Useful at scale — checking fifty machines individually is not realistic, and forwarding their events to one place is how that gets solved.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/WINDOWS__4.-EVENT-VIEWER__5.-Explain-Subscriptions.jpg" alt="Event Viewer subscriptions for remote log collection"/>
</p>
<br />

<h2>Outcome</h2>

Comfortable navigation of Event Viewer, an understanding of what each log type holds, and the filtering habit that makes it usable — plus awareness of subscriptions as the route to centralised logging across multiple machines.

<p>
LINK BACK TO THE MAIN PROJECT CONTENTS PAGE - https://github.com/wahidonchain/Windows-11-Inside-Virtualbox
</p>
