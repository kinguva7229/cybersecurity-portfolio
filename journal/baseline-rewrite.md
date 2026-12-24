# Baseline rewrite: what happens when you type a URL and press Enter

**Dec 24, 2026. Written from memory after two days of networking labs. Compare with [baseline.md](baseline.md).**

1. I type the address, hit enter
2. my router masquerades my private ip changes it to my home network's notes the conversion down in a table and forwards the request to the dns server
3. dns matches the the name to the ip of the server which contains the data i need and sends it back to my router which forwards it to my computer
4. my laptop via my router and wifi then forms a tls chanel to and from github and send http formatted requests using tcp over the the secure channel and sends and recives data

## Corrections after review

- TCP comes before TLS. The TCP handshake opens the connection, then TLS encrypts it, then HTTP runs inside.
- During TLS, the server proves its name with a certificate, and the browser checks it before asking for the page.
