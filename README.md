# Help Desk Portfolio

A help desk simulation I built to practice real support work, with departments, an agent, and a live ticketing system. The employees and tickets are made up.

**[View the portfolio site](https://itsjaden2605.github.io/help-desk-portfolio/)**

## What I built

- **Active Directory:** a Windows Server 2022 domain controller in Azure, where I created, changed, and deleted users and groups
- **Ticketing:** osTicket, running on my own PC in Podman containers
- **Tickets I worked:** reset passwords for an employee who couldn't log in after PTO and again when a password expired, and added a new hire to the Sales group

**Tickets received**

![Open ticket queue in osTicket with the three practice tickets](images/ticket-queue-open.png)

**Tickets resolved**

![Closed ticket queue in osTicket with the three practice tickets](images/ticket-queue-closed.png)

**Password reset checked in Active Directory**

![Alex Rivera's account set to change password at next logon](images/ad-password-reset.png)

## Problems I ran into

- **Missing tickets:** I set up a new department, and its tickets weren't showing in my open tickets. I confirmed they existed, so I knew it was a visibility problem and not a missing ticket. My agent account didn't have access to that department. I added it, and the tickets showed up.
- **Rejected emails:** osTicket checks for real email domains, so my made-up one didn't work. I switched to a real one.
- **Guest form:** guests couldn't use my help topic until its name ended in "(guest)."

## What I learned

The difference between an OU and a security group. An OU organizes accounts and decides which policies apply to them, while a security group controls what a person can access, such as folders.

## How AI was used

Claude Code helped plan the lab and gave me commands, including the one to remote into my Azure server. It helped find the cause of the osTicket problems, helped write this page, and built the portfolio site. I ran the setup, worked the tickets, and wrote the project write-ups.
