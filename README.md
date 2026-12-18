# Sistema de Atendimento para Clínicas

Sistema web sob medida para clínicas médicas populares: **telefonia, recepção e caixa trabalham juntos**, cada setor no seu computador, com a fila atualizada em segundos e sem papel.

Comecei como projeto de estudo no meu tempo livre e ele virou um sistema real, desenvolvido para a clínica médica da minha família em São Gonçalo (RJ).

> 🔒 **Código-fonte privado.** Este repositório apresenta o projeto. Para ver o sistema funcionando ou contratar uma versão para o seu negócio, entre em contato.

## Telas

**Recepção:** agenda do dia por médico, chegada dos pacientes e ordem de atendimento
![Tela da recepção](imagens/recepcao.png)

**Caixa:** fila atualizada sozinha, com as prioridades por lei no topo
![Tela do caixa](imagens/caixa.png)

**Telefonia:** marcação de consultas e exames
![Tela da telefonia](imagens/telefonia.png)

**Entrada:** cada funcionária com o próprio login, no setor do seu computador
![Tela de entrada](imagens/entrada.png)

*Telas com dados fictícios.*

## O que o sistema faz

- Marcação de consultas e exames por médico e especialidade
- Número de chegada para cada paciente e fila do caixa atualizada em segundos em todos os computadores
- Prioridades por lei (Lei 10.048/2000 e Estatuto da Pessoa Idosa): idosos 80+ primeiro, depois as demais prioridades e então a ordem de chegada
- A recepção ajusta a ordem arrastando o paciente, e fica registrado quem mudou
- Lista de cada médico na ordem certa de atendimento
- Particular ou convênio, com número da carteirinha
- Login individual, senha provisória no primeiro acesso e verificação em duas etapas para o administrador
- Registro de auditoria de cada ação (quem marcou, recebeu, mudou a ordem ou liberou)
- Backup automático duas vezes por dia, criptografado, guardado fora do servidor

## Tecnologias

| Parte | Tecnologia |
| --- | --- |
| Front-end | HTML, CSS e JavaScript puros, sem framework |
| Back-end | Python 3 (biblioteca padrão), API REST em JSON |
| Banco de dados | SQLite |
| Segurança | HTTPS, senhas com PBKDF2, TOTP (duas etapas), bloqueio por tentativas, auditoria |
| Infraestrutura | Servidor Linux (Ubuntu) no Brasil, Caddy, systemd, firewall |
| Backup | Criptografia com age e envio automático com rclone |

## Arquitetura

```
 Telefonia ─┐
 Recepção  ─┼── navegador ── HTTPS ── Caddy ── Python (API) ── SQLite
 Caixa     ─┘                                        │
                                                     └── backup criptografado (age + rclone)
```

Os computadores da clínica não guardam dados de pacientes: tudo fica no servidor, com acesso administrativo restrito.

## Contato

Desenvolvo sistemas sob medida para clínicas e pequenos negócios em Niterói, São Gonçalo e Maricá (RJ).

- LinkedIn: [seu perfil](https://www.linkedin.com/in/SEU-PERFIL)

---

© 2026 Marcos. Todos os direitos reservados. Veja [LICENSE](LICENSE).
