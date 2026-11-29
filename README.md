# Desafio DIO - Brute Force com Kali Linux e Medusa

Repositorio criado para entregar o desafio pratico da DIO sobre testes de forca bruta em ambiente controlado.

> **Observacao:** Todos os testes aqui foram documentados apenas para estudo de seguranca defensiva e ofensiva em ambiente virtualizado e isolado (Host-Only), sem contato com redes externas.

---

## Ambiente usado nos testes

Para montar o laboratorio, o cenario utiliza duas maquinas virtuais no VirtualBox configuradas em rede interna (Host-Only) para isolar o trafego:

- **Maquina Atacante:** Kali Linux (`192.168.56.102`)
- **Maquina Alvo:** Metasploitable 2 (`192.168.56.101`)

---

## 1. Reconhecimento com Nmap

Primeiro passo antes de rodar qualquer ataque foi verificar quais portas estavam abertas no alvo usando o Nmap:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
