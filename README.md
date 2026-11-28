# Microsoft Entra ID Home Lab

### CompTIA A+ · Aspiring IT Helpdesk / Service Desk (L1)

Hi, I'm **Oleksiy Kostenko**. This is the cloud side of my [Active Directory home lab](https://github.com/oleksiy-kostenko/ad-lab). I use the free version of Microsoft Entra ID to practise everyday help desk tasks: new starters, password and MFA resets, sign-in problems and employees leaving.

## Skills shown in this lab

| Skill | Where to see it |
|---|---|
| Creating user accounts | [Ticket 1](#ticket-1-new-hr-intern) |
| Resetting passwords and setting up MFA | [Ticket 2](#ticket-2-password-reset-and-mfa-setup) |
| Registering MFA again for a new phone | [Ticket 3](#ticket-3-new-phone) |
| Troubleshooting with sign-in logs | [Ticket 4](#ticket-4-failed-sign-in) |
| Removing access when someone leaves | [Ticket 5](#ticket-5-employee-leaving) |
| Bulk user creation with a CSV file | [Creating users](#2-creating-users) |
| Security groups | [Creating groups](#3-creating-groups) |
| Admin roles and least privilege | [Admin account](#4-creating-an-admin-account) |

**Jump to:** [Help desk tickets](#1-help-desk-practice-tickets) · [Users](#2-creating-users) · [Groups](#3-creating-groups) · [Admin account](#4-creating-an-admin-account) · [Security](#5-security-defaults-and-mfa) · [Cloud Sync](#6-connecting-ad-with-cloud-sync-in-progress)

---

## 1. Help desk practice tickets

> [!NOTE]
> These are practice scenarios in my home lab, not tickets from a real job. I follow one made-up employee, **Olivia Stone**, from her first day until she leaves. I do the admin work with a separate account, `lab.admin`.

| Ticket | Request | Result |
|---|---|---|
| [1. New HR intern](#ticket-1-new-hr-intern) | Create an account for a new starter | Account created and added to HR |
| [2. Password reset](#ticket-2-password-reset-and-mfa-setup) | I couldn't sign in as the new user | Password reset and MFA set up |
| [3. New phone](#ticket-3-new-phone) | She can't approve sign-ins | MFA registered again |
| [4. Failed sign-in](#ticket-4-failed-sign-in) | "It says my password is wrong" | Cause found in the logs (50126) |
| [5. Employee leaving](#ticket-5-employee-leaving) | Remove her access | Sign-in blocked and tested |

---

### Ticket 1: New HR intern

**Request:** Olivia Stone is starting as an HR intern and needs an account.

**What I did:**
- Created her account in Entra ID.
- Added her details: job title (Intern), department (Human Resources), company, employee ID, hire date and office (Porto).
- Added her to the HR security group.
- Did not give her an admin role.

<p align="center"><img width="650" alt="Reviewing Olivia's details before creating her account" src="https://github.com/user-attachments/assets/0a3c6802-169c-4c73-800a-2bbaa52260a8" /></p>

**Why no admin role:** Her job doesn't need admin access. I followed **least privilege**, which means giving only the access needed for the job. Global Reader can't change settings, but it can view almost all admin information, so it would be too much.

**Result:** I checked that Olivia appeared in the Users list and in the HR group. Her sign-in is tested in Ticket 2.

**What I learned:** Read-only admin access is still admin access. Being in a department doesn't mean someone needs an admin role.

*The company and employee details are made up.*

---

### Ticket 2: Password reset and MFA setup

**Problem:** I didn't save the temporary password when I created Olivia's account, so I couldn't sign in as her. This really happened while I was working in my lab.

**What I did:**
- Reset her password in Entra ID using `lab.admin`.
- Opened a private browser window.
- Signed in as Olivia with the new temporary password.

Olivia was asked to choose a new password before continuing:

<p align="center"><img width="380" alt="Olivia asked to update her password" src="https://github.com/user-attachments/assets/3eeb7f95-1cbc-4e81-b440-bf2ae01f3f03" /></p>

#### Setting up MFA

After choosing a new password, Olivia was asked to set up MFA, because security defaults were enabled. The QR code connects Microsoft Authenticator to her account, so I hid it for security.

<p align="center"><img width="380" alt="MFA setup with the QR code hidden" src="https://github.com/user-attachments/assets/0a7372cc-a66f-427f-a9bf-f38df3514944" /></p>

I scanned the QR code and completed the setup. Microsoft Authenticator became her default sign-in method.

<p align="center"><img width="380" alt="Microsoft Authenticator added for Olivia" src="https://github.com/user-attachments/assets/a4aa26cf-d946-46e4-9292-5920bd8b6f0b" /></p>

**How MFA protects the sign-in:** the password is **something she knows**, and the phone with Authenticator is **something she has**. A screen lock or app lock helps stop someone else from using the phone. This means a stolen password on its own is less likely to be enough to get in.

**Result:** Olivia set a new password and completed MFA setup.

**What I learned:** An admin can reset a user's password without knowing the old one. I also need to copy the temporary password before closing the reset panel.

---

### Ticket 3: New phone

**Request:** Olivia has a new phone and can't approve sign-ins because she no longer has the old one.

**Step 1:** I checked which MFA method was registered on her account.

<p align="center"><img width="800" alt="Olivia's authentication methods before the reset" src="https://github.com/user-attachments/assets/d5e331f4-6612-48b4-bd89-45bdbd6b49bd" /></p>

**Step 2:** I required her to register MFA again. Before confirming, Entra ID warns which methods will be affected.

<p align="center"><img width="650" alt="Confirmation message for requiring Olivia to register MFA again" src="https://github.com/user-attachments/assets/93540efe-7aea-4866-8265-cb926d175c8c" /></p>

**Step 3:** I revoked her sign-in sessions.

<p align="center"><img width="399" alt="Message showing that Olivia's sign-in sessions were revoked" src="https://github.com/user-attachments/assets/0422c246-32b7-4f75-a7f7-c17005e11699" /></p>

**Step 4:** I removed her old Authenticator entry, then signed in as Olivia and set up Microsoft Authenticator again.

**Result:** Microsoft Authenticator was set up on Olivia's account again.

**What I learned:** If a user loses their old phone, an admin can make them register MFA again and revoke their sessions. In a real company, I would first confirm the person's identity, following the company's process, because an attacker could ask for an MFA reset.

*I used the same phone to act as the new one.*

---

### Ticket 4: Failed sign-in

**Request:** "I can't sign in. It says my password is wrong."

**The story:** Olivia gets stopped at the password screen. For this practice ticket, I caused the problem myself by entering a wrong password in a private browser window, so I could see what a user would see.

<img width="480" height="412" alt="1-failed-sign-in" src="https://github.com/user-attachments/assets/623b8d5c-d008-468f-b355-452183ad2907" />


**What I checked:** As `lab.admin`, I opened Olivia's sign-in logs and found an entry with the status **Failure**. The times in this view are shown in UTC.

<p align="center"><img width="900" alt="Sign-in log showing a failed sign-in" src="https://github.com/user-attachments/assets/05be0eaa-e0f6-48cf-8908-1872dcdd8217" /></p>

I opened the entry to find the reason:

<p align="center"><img width="650" alt="Sign-in details showing error code 50126" src="https://github.com/user-attachments/assets/4576afe7-caa1-49e4-b3ed-1858f959a7b1" /></p>

**Cause:** Error code **50126**, invalid username or password. In this test, the cause was the wrong password I entered on purpose.

**Result:** I signed in again with the correct password. The logs show new **Success** entries after the failed attempt.

<p align="center"><img width="800" alt="Sign-in log showing successful sign-ins after the failure" src="https://github.com/user-attachments/assets/47b00809-6106-4029-b168-dc9a131026e2" /></p>

I opened the latest one. It shows a successful sign-in with **multifactor authentication** as the requirement.

<p align="center"><img width="650" alt="Details of the successful sign-in" src="https://github.com/user-attachments/assets/621a6484-52d5-4b57-8a7c-a6d4941b9ca0" /></p>

The entry says the MFA requirement was "satisfied by claim in the token". This means MFA had already been passed and that proof was reused, so this entry alone doesn't mean there was a new phone prompt.

**What I learned:** The sign-in screen mentions both the account and the password, so I shouldn't guess the cause from it. The sign-in logs show why an attempt failed, and I should check them before changing anything, such as resetting the password.

---

### Ticket 5: Employee leaving

**Request:** "Olivia's internship ends today. Please remove her access."

**Why it matters:** An account left active after someone leaves is a security risk, because the person, or someone with their login details, could still try to use it.

**Before:** Her account was **Enabled**, with 1 group membership (HR) and no assigned roles.

<img width="1186" height="690" alt="2-before" src="https://github.com/user-attachments/assets/4092e4a5-7cb3-4716-83bd-5c4ce221f23d" />


**Step 1: Disabled the account** to block new sign-ins. Entra ID confirmed the update.

<img width="782" height="144" alt="3-account-disabled" src="https://github.com/user-attachments/assets/c5f0de21-488d-412b-859f-581f9959d883" />


**Step 2: Revoked her sessions,** because she might still have been signed in somewhere.

<img width="994" height="126" alt="4-sessions-revoked" src="https://github.com/user-attachments/assets/341cb60e-dabe-4a95-9970-1d0e4bef4f96" />


**Step 3: Removed her from HR,** because she no longer needs the access that comes with the group.

<img width="1161" height="144" alt="5-hr-removed" src="https://github.com/user-attachments/assets/b7aab109-e0f2-47e3-b219-d6766b93ceec" />


**After:** The account was **Disabled**, with **0 group memberships** and **0 assigned roles**.

<img width="907" height="642" alt="6-after" src="https://github.com/user-attachments/assets/4f5af365-8e96-4374-8aee-160e8aa2ee73" />


**Test:** I tried to sign in as Olivia, and she was blocked.

<img width="480" height="365" alt="7-sign-in-blocked" src="https://github.com/user-attachments/assets/11493d9a-68ad-44b7-a958-21477763edea" />


**Result:** Her access was removed and the sign-in test confirmed she was blocked. I didn't delete the account, because a company may need to keep it for a while, depending on its rules.

**What I learned:** The message said the account was "locked", although I had disabled it. A support person shouldn't rely only on the message, and should also check the account's status. After removing access, I should check that it worked.

---

## 2. Creating users

I started off by creating 4 test users by hand, to understand how accounts are set up. The fifth account in the list is my original admin account.

<p align="center"><img width="800" alt="Users list with 4 test users and the original admin account" src="https://github.com/user-attachments/assets/6b4099f5-93b0-43a7-848e-803031e52e65" /></p>

Next, I practised bulk creating with a CSV file. When several people start at once, this is much quicker than adding them one by one.

For security reasons I won't show the original file. This is an example copy of it, with an example domain and hidden passwords:

<p align="center"><img width="750" alt="Example copy of the CSV file with 20 users, an example domain and hidden passwords" src="https://github.com/user-attachments/assets/d5da9a73-61d1-4437-898b-19fbfa802640" /></p>

Uploading the file:

<p align="center"><img width="317" alt="Bulk create showing that the file uploaded successfully" src="https://github.com/user-attachments/assets/081bad91-4042-4639-8574-f7b6b1ffae04" /></p>

**Result:** all 20 new users appeared in Entra ID, bringing the list to 25 accounts, including my original admin account.

<p align="center"><img width="800" alt="Users list showing 25 users found" src="https://github.com/user-attachments/assets/6c50123d-a8dd-4150-b0d0-c747b311ffba" /></p>

---

## 3. Creating groups

| Type | How members are added |
|---|---|
| **Assigned** | We add and remove users by hand |
| **Dynamic User** | Users are added and removed automatically, as long as their profile fits the group's rules (for example, their department) |

Dynamic groups cut down on boring, repetitive work, but they need a paid licence (Entra ID P1). I'm using the free version, so I used **Assigned**. Even though I haven't practised with dynamic groups, I've read extensively about them to learn how they work.

<p align="center"><img width="750" alt="New group screen showing the Assigned and Dynamic membership types" src="https://github.com/user-attachments/assets/77b70e63-b13d-46ac-8ded-c8cb3145d79e" /></p>

I created 7 groups to match the 7 departments in my AD lab: **Sales, Support, Operations, Finance, Marketing, HR and IT**. I used the same names so both labs follow the same company structure.

They are all security groups, which are normally used to control what people can access. Instead of giving access to each person one by one, you give it to the group, and its members get it.

<p align="center"><img width="800" alt="List of 7 security groups with assigned membership" src="https://github.com/user-attachments/assets/4f7bb866-3af6-4951-92d2-533b16a20635" /></p>

---

## 4. Creating an admin account

**What I did:** I created a separate cloud-only account called `lab.admin` and assigned it the Global Administrator role.

**Why:** I didn't want to use my personal sign-up account for everyday admin work. Microsoft also recommends cloud-only accounts for cloud admin roles, so a problem in a local AD doesn't reach them through sync.

**What for:** To manage the lab, including users, groups, admin roles and security settings. My original account stays as a backup in case I can't get into `lab.admin`.

> [!IMPORTANT]
> Global Administrator has very broad control, so it should be protected with MFA. In a real company, only a few people should have it, and other staff should get a role with only the access they need.

<p align="center"><img width="700" alt="Creating lab.admin with the Global Administrator role" src="https://github.com/user-attachments/assets/8f0b3c54-a6e5-4dc0-b6a0-cd95c3f02ca3" /></p>

---

## 5. Security defaults and MFA

I checked that security defaults were enabled. They require users to register for multifactor authentication (MFA), which adds a second step to protect accounts.

<p align="center"><img width="800" alt="Security defaults set to Enabled" src="https://github.com/user-attachments/assets/ec845d74-88ac-4671-9e59-6ba0e0236b7b" /></p>

When signing in with `lab.admin` for the first time, I was asked to change the password before continuing.

<p align="center"><img width="420" alt="lab.admin asked to update the password at first sign-in" src="https://github.com/user-attachments/assets/02b572b9-5b72-44fa-8cb3-de278cddcd98" /></p>

Because security defaults were enabled, `lab.admin` was then required to set up MFA.

<p align="center"><img width="420" alt="lab.admin required to set up multifactor authentication" src="https://github.com/user-attachments/assets/d29f6e69-6b94-4761-9f24-3f1107860f64" /></p>

I set up Microsoft Authenticator, and it became the default sign-in method. This completed the MFA registration.

<p align="center"><img width="350" alt="Microsoft Authenticator added for lab.admin" src="https://github.com/user-attachments/assets/8dee98da-d77b-4c5d-a747-e17c6329baa4" /></p>

---

## 6. Connecting AD with Cloud Sync (in progress)

> [!WARNING]
> **Not working yet.** The agent fails to register with Microsoft, so my AD users aren't synced.

### Why connect them?

The goal is one account for each person, for both the office network and the cloud.

- **Without sync,** a new employee needs two separate accounts. When they leave, both have to be disabled. If one is forgotten, they may still be able to get in.
- **With sync,** the user is created once in AD and also appears in Entra ID. With password hash sync, they use the same password for both. If the account is disabled in AD, the cloud account gets disabled too after it syncs.

For synced users, AD is the main copy. Details like name, job title, department and synced group members are changed in AD. In Entra ID, they can still be added to cloud groups and given admin roles, and their sign-in logs can be checked. Synced AD groups show up separately from the cloud groups I made. This part is what I've learned so far.

<details>
<summary><b>Click to see the setup steps and troubleshooting</b></summary>

### Preparing

I added the Hybrid Identity Administrator role to `lab.admin` to prepare for Cloud Sync.

<p align="center"><img width="800" alt="lab.admin with the Global Administrator and Hybrid Identity Administrator roles" src="https://github.com/user-attachments/assets/85f2ea45-8e2d-42b7-8236-33a4a8dad9f2" /></p>

Before syncing, I signed in to Entra ID from my domain controller as `lab.admin`. This also confirmed that the admin account works. At this point, the directory had 26 users and 7 groups.

<p align="center"><img width="750" alt="Entra ID opened on the domain controller, showing 26 users and 7 groups" src="https://github.com/user-attachments/assets/429af51a-0f73-430a-a2d4-7f4ecd646d54" /></p>

### Downloading the agent

The agent is the link between my local Active Directory and Entra ID. I downloaded it on my domain controller (DC01). At this point, no agents were registered yet.

<p align="center"><img width="750" alt="Downloading the Cloud Sync provisioning agent" src="https://github.com/user-attachments/assets/14764cef-be60-4a03-82ca-3864cc6b60c3" /></p>

### The service account (gMSA)

A **service account** is used by a program, not a person. A **group Managed Service Account (gMSA)** is a special type of service account, where Windows creates and changes the password automatically.

I chose "Create gMSA" in the setup wizard. Creating it needs domain admin permission.

| Account | What it's for |
|---|---|
| `lab.admin` | Signing in to Entra ID during setup |
| Domain Administrator | Giving permission to create the gMSA in AD |
| gMSA | The account the agent runs under |

<p align="center"><img width="800" alt="Setup screen for creating the group managed service account" src="https://github.com/user-attachments/assets/32fff42c-53ec-42a3-b959-6b0d8937ee2a" /></p>

<img width="881" height="621" alt="8-cloud-sync-gmsa" src="https://github.com/user-attachments/assets/a078788b-2518-4293-9527-943ab500f192" />


### Troubleshooting: agent registration

**Problem:** The setup created the gMSA, but failed when registering the agent with Microsoft: "Connector registration failed".

<p align="center"><img width="700" alt="Connector registration failed error in the setup wizard" src="https://github.com/user-attachments/assets/f9663795-983d-4e08-97a0-3da5c029ead0" /></p>

**What was checked and tried (with AI help):**
- The registration address resolved in DNS, and DC01 could connect to it on port 443.
- In a connection test, the certificate was issued by Microsoft. No WinHTTP proxy was set.
- Event Viewer showed a more detailed error: "There was no endpoint listening" at the registration address.
- The same error was publicly reported on 21 November 2026. There was no confirmed fix when it was checked on 28 November 2026.
- Added the TLS 1.2 settings listed in Microsoft's requirements and restarted DC01.

AI guided the checks, ran tests and log searches on DC01, retried the registration once, added the TLS settings and restarted the server.

**Status:** The cause is still unknown and sync is not set up yet.

</details>

---

## What's next

- Practise handling tickets in a ticketing system
- Troubleshoot Windows and AD problems in my [AD lab](https://github.com/oleksiy-kostenko/ad-lab)
- Fix the Cloud Sync error and sync my AD to Entra ID
- Practise Microsoft 365: licences, mailboxes and Teams

## A note on AI

I used AI as a study helper. It guided me through the lab and the practice tickets, made the CSV file, edited screenshots, helped write this page and helped troubleshoot Cloud Sync, as described above.
