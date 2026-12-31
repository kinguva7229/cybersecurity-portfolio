# SSRF notes

**Dec 31, 2026. PortSwigger lab: Basic SSRF against the local server.**

## What happened

The stock checker made the server fetch a URL that I controlled, through the dropdown's option `value`. I changed that value to `http://localhost/admin/delete?username=carlos`. The server fetched it and ran the delete.

## Why it worked

The admin page only trusts requests from the machine itself (loopback). My browser can't reach it and gets refused. The server can, so by making the server fetch the address for me, I borrowed its trust.

## The pattern to remember

SSRF = make a server send a request on your behalf. The danger is what the server can reach that you can't: internal admin pages, and in the cloud, the credentials endpoint. That cloud version is the attack for Project 1.
