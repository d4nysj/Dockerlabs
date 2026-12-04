# DockerLabs: write-ups de pentesting

35 máquinas vulnerables de [DockerLabs](https://dockerlabs.es/) resueltas y documentadas paso a paso, de la enumeración inicial a root.
Las hago para entrenar el día a día de una auditoría: reconocimiento, explotación de servicios y aplicaciones web, y escalada de privilegios en Linux.

## Cómo está organizado

- Una carpeta por dificultad (`Muy Facil/` y `Facil/`) y un archivo por máquina.
- Cada write-up sigue el mismo orden: **reconocimiento** (nmap y enumeración de servicios), **acceso inicial** (la vulnerabilidad y cómo se explota), **escalada de privilegios** y lo aprendido.
- Herramientas habituales: nmap, gobuster/feroxbuster, Burp Suite, hydra, sqlmap, smbclient, steghide, netcat y GTFOBins.

## Técnicas que se repiten

sudo (25), Enumeración web (16), SUID (13), Fuerza bruta SSH (11), Subida de ficheros (9), Fuerza bruta (7), FTP anónimo (6), RCE (5).

## Índice

| Máquina | Dificultad | Acceso inicial | Escalada |
|---|---|---|---|
| [Acme](Muy%20Facil/Acme.md) | Muy fácil | Enumeración de servicios | sudo, SUID |
| [Borazuwarah](Muy%20Facil/Borazuwarah.md) | Muy fácil | Fuerza bruta SSH, Esteganografía | sudo |
| [Break My SSH](Muy%20Facil/Break%20My%20SSH.md) | Muy fácil | Fuerza bruta | sudo |
| [First Hacking](Muy%20Facil/First%20Hacking.md) | Muy fácil | FTP anónimo | — |
| [HedgeHog](Muy%20Facil/HedgeHog.md) | Muy fácil | Subida de ficheros, Fuerza bruta SSH | sudo |
| [MicroBug](Muy%20Facil/MicroBug.md) | Muy fácil | SMB | — |
| [Obsession](Muy%20Facil/Obsession.md) | Muy fácil | Fuerza bruta SSH, FTP anónimo, Enumeración web | sudo |
| [Tproot](Muy%20Facil/Tproot.md) | Muy fácil | Enumeración de servicios | — |
| [Trust](Muy%20Facil/Trust.md) | Muy fácil | Fuerza bruta SSH, Enumeración web | sudo |
| [Vacaciones](Muy%20Facil/Vacaciones.md) | Muy fácil | Fuerza bruta SSH, Enumeración web | sudo |
| [-pn](Facil/-pn.md) | Fácil | Subida de ficheros, FTP anónimo, RCE | — |
| [Amor](Facil/Amor.md) | Fácil | Fuerza bruta SSH, Esteganografía | sudo, SUID |
| [AnonymousPingu](Facil/AnonymousPingu.md) | Fácil | Subida de ficheros, FTP anónimo | sudo |
| [Bypassme](Facil/Bypassme.md) | Fácil | SQL injection, Enumeración web | SUID, Cron |
| [Candy](Facil/Candy.md) | Fácil | Subida de ficheros, WordPress / CMS | sudo |
| [ConsoleLog](Facil/ConsoleLog.md) | Fácil | Fuerza bruta SSH, Enumeración web, Node.js | sudo |
| [Dockerlabs](Facil/Dockerlabs.md) | Fácil | Subida de ficheros, Enumeración web | sudo |
| [File](Facil/File.md) | Fácil | Subida de ficheros, Fuerza bruta, FTP anónimo | sudo, SUID |
| [Galeria](Facil/Galeria.md) | Fácil | Subida de ficheros, Enumeración web | sudo, SUID |
| [Injection](Facil/Injection.md) | Fácil | SQL injection | SUID |
| [kmspwned](Facil/kmspwned.md) | Fácil | SQL injection | SUID, Cron |
| [Library](Facil/Library.md) | Fácil | Fuerza bruta SSH, Enumeración web | sudo |
| [Los3Hackers](Facil/Los3Hackers.md) | Fácil | SQL injection, Fuerza bruta, Enumeración web | SUID, Cron |
| [Los40Ladrones](Facil/Los40Ladrones.md) | Fácil | Fuerza bruta SSH, Enumeración web | sudo |
| [Mirame](Facil/Mirame.md) | Fácil | SQL injection, Fuerza bruta, Esteganografía | sudo, SUID |
| [NodeClimb](Facil/NodeClimb.md) | Fácil | Fuerza bruta, FTP anónimo | sudo |
| [Pequeñas-Mentirosas](Facil/Peque%C3%B1as-Mentirosas.md) | Fácil | Fuerza bruta SSH | sudo |
| [PingCTF](Facil/PingCTF.md) | Fácil | RCE | sudo, SUID |
| [Psycho](Facil/Psycho.md) | Fácil | LFI / path traversal, Enumeración web | sudo, SUID |
| [Upload](Facil/Upload.md) | Fácil | Subida de ficheros, Enumeración web, RCE | sudo |
| [Verdejo](Facil/Verdejo.md) | Fácil | Fuerza bruta | sudo |
| [WalkingCMS](Facil/WalkingCMS.md) | Fácil | Fuerza bruta, RCE, WordPress / CMS | sudo, SUID |
| [WarGames](Facil/WarGames.md) | Fácil | Enumeración web | sudo, SUID |
| [WhereIsMyWebShell](Facil/WhereIsMyWebShell.md) | Fácil | Subida de ficheros, Enumeración web, RCE | — |
| [Winfake](Facil/Winfake.md) | Fácil | Fuerza bruta SSH | — |

> Las técnicas del índice son las principales de cada write-up; el detalle completo está en cada archivo.

## Aviso legal

Todo está hecho en entornos de práctica y con fines educativos. No apliques estas técnicas en sistemas sin autorización explícita.

---
Más proyectos y guías en [danielsanjuan.com](https://danielsanjuan.com) · Certificado eJPT y eCPPT (INE).
