# Security Identifier (SID)


## Overview

Windows Domain

SID

Domain account and Local account

## Windows Domains

A Windows domain represents both a security and administrative boundary within a Windows network

Computers and users can be added to or removed from a domain

Joining a computer to a domain means that it must abide by certain rules, or policies, that are enforced throughout the domain


* Domains consist of three general types of computers:
>
> Domain Controllers (DCs)
>
> Member Servers
>
> Client Computers

DCs provide a central source of security and administrative control to a Windows domain

That’s the reason why DCs are arguably the most important machines in a Microsoft domain environment and are a prime target for attackers!

## Which DC is Running?

Categorized based on the version of the OS running on DC

A domain can consist of any version of Windows computers, but the domain as a whole is identified by the version of the OS being used on the DCs

## User Accounts

Each account is assigned a unique Security Identifier (SID)

When discussing activities, its very important to distinguish between the 
* user (human being) and the 
* user account (set of credentials that represent a particular person or object to the network)

Example: 
* Windows records activities based on the user account involved, but it cannot determine which user was actually sitting at a keyboard ☺

## Security Identifier (SID)

`Any group or user that was not created by default will have a relative ID greater than 1000`

SID example: S-1-5-21-1463437245-1224812800-863842198-1001

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-b45fca74-7fff-d4da-4a70-aebe512aa5c0">
S | 1 | 5 | 21-3623811015-3361044348-30300820 | 1012
-- | -- | -- | -- | --
SID | Revision Level (SID version specification) | Identifier Authority Value | Domain or Local computer identifier | Relative ID.

</b><!--EndFragment-->

## Finding SIDs

You can use the following from your cmd:
```
whoami /user
```

Or using wmic to get local account:
```
wmic useraccount get name,sid 
```

If you know the user name:
```
wmic useraccount where name="USER" get sid
```

## Well-known SIDs

<img width="722" height="292" alt="image" src="https://github.com/user-attachments/assets/853cd17a-f09f-4469-a68b-9d5acb6a02b9" />

## Account Types 

<img width="756" height="238" alt="image" src="https://github.com/user-attachments/assets/74ff307b-c130-458e-9729-1afdceb31c24" />

## Account Types - Local

Local accounts are stored in local computer’s SAM and valid only on that computer

Local accounts can be:
* **Computer accounts:** Represent a computer to the network
* **User accounts:** Represent a user to the network
* **Service accounts:** Represent a service to the network

## Security Identifiers - SAM Database

<img width="640" height="405" alt="image" src="https://github.com/user-attachments/assets/f67a2939-dd7a-458b-bc15-1338716444b7" />

## Account Types – Cont.

<img width="702" height="391" alt="image" src="https://github.com/user-attachments/assets/0929d5b2-e7c6-4b3e-bfbc-391784428271" />

## Account Types – Domain

<img width="771" height="332" alt="image" src="https://github.com/user-attachments/assets/379e59b4-28e2-42d2-a20c-05046e8cd6fd" />

## Groups

A group is simply a collection of accounts to which various capabilities can be assigned

Example: 
* a group might be Development Employees


## Local Accounts within a Domain

Local accounts continue to exist even when computers come together to form a domain!

DCs contain domain accounts and only domain accounts!

All other computers that participate in a domain still retain their local accounts

Result, most computers in a domain can be accessed either by logging on with a domain account or by logging on directly to one of the computer’s local accounts
In practice once a computer is joined to a domain, the local accounts are no longer used but they might still exist!














