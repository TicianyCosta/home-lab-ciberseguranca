# Home Lab de Cibersegurança: Análise de Logs SSH

## Objetivo
Montar um ambiente virtualizado para praticar redes, Linux e monitoramento de segurança com foco em SOC.

## Ferramentas
- Oracle VirtualBox
- Kali Linux (origem das tentativas)
- Ubuntu 25.10 (máquina monitorada)
- OpenSSH, nmcli, journalctl, grep

## Arquitetura
| Máquina | Função | Rede               |
|---------|--------|--------------------|
| Kali    | Origem | NAT + Rede Interna |
| Ubuntu  | Alvo   | NAT + Rede Interna |

## Problema encontrado e solução
- **Sintoma:** o Kali não acessava o Ubuntu por SSH.
- **Causa:** eu usava o IP da interface NAT, igual nas duas VMs, e a rede interna estava sem IPv4.
- **Solução:** configurei IPs estáticos na rede interna.

```bash
sudo nmcli con add type ethernet ifname <interface> con-name homelab ipv4.method manual ipv4.addresses <IP>/24
sudo nmcli con up homelab
```

## Exercício: falhas de login via SSH
Simulei, no meu próprio lab, tentativas de acesso com senha errada e investiguei os registros no Ubuntu.

```bash
sudo journalctl -u ssh -f
sudo journalctl -u ssh | grep "Failed password" | grep -oP 'from \K\S+' | sort | uniq -c
```

## Evidências

### 1. IP estático no Ubuntu
![IP estático no Ubuntu](prints/01-ubuntu-ip-estatico.png)

### 2. Acesso SSH a partir do Kali
Antes, a conexão era recusada. Depois de configurar a rede interna, o acesso funcionou.

![Acesso SSH do Kali ao Ubuntu](prints/02-kali-ssh.png)

### 3. Falhas de login e análise dos logs
![Tentativas de login no Kali e logs no Ubuntu](prints/03-ssh-logs.png)

## Relatório do incidente (simulado)

**Data:** 04/12/2026

| Horário  | Evento |
|----------|--------|
| 17:56:49 | Login SSH bem-sucedido a partir do Kali (teste de acesso) |
| 17:58:02 | 1ª falha de senha |
| 17:58:07 | 2ª falha de senha |
| 17:58:11 | 3ª falha de senha |
| 17:58:13 | Conexão encerrada antes da autenticação |

**Análise:** 3 falhas para o usuário `vboxuser`, vindas do mesmo IP interno. Não houve login bem-sucedido nessa sequência.

**Veredito:** atividade simulada e autorizada. Em produção, repetições desse padrão poderiam indicar força bruta (MITRE ATT&CK T1110).

**Recomendações:**
- Usar autenticação por chave SSH
- Desativar login por senha após configurar as chaves
- Implementar fail2ban
- Criar alertas para falhas repetidas

## Aprendizados
- Diferença entre NAT e Rede Interna no VirtualBox
- Configuração de IP estático no Linux
- Leitura de logs de autenticação

## Obrigada por acompanhar minha prática!!!❤️
