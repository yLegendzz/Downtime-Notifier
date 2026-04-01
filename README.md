<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:6366f1,100:8b5cf6&height=220&section=header&text=Downtime%20Notifier&fontSize=70&fontColor=ffffff&fontAlignY=38&desc=Monitore%20status%20de%20usu%C3%A1rios%20e%20bots%20em%20tempo%20real&descSize=18&descAlignY=60&descColor=e0e7ff&animation=fadeIn" width="100%"/>

<br/>

<img src="https://img.shields.io/badge/Discord%20Bot-Downtime%20Notifier-6366f1?style=for-the-badge&logo=discord&logoColor=white"/>
<img src="https://img.shields.io/badge/Versão-1.0-8b5cf6?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Status-Online-22c55e?style=for-the-badge"/>

<br/><br/>

<a href="https://discord.com/api/oauth2/authorize?client_id=1464774239092605094&permissions=2416045120&scope=bot%20applications.commands">
  <img src="https://img.shields.io/badge/➕%20Adicionar%20ao%20Servidor-5865F2?style=for-the-badge&logo=discord&logoColor=white"/>
</a>
<a href="https://discord.gg/jrACtjtSRX">
  <img src="https://img.shields.io/badge/💬%20Servidor%20de%20Suporte-7289DA?style=for-the-badge&logo=discord&logoColor=white"/>
</a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=6366F1&center=true&vCenter=true&width=700&lines=Monitore+usu%C3%A1rios+e+bots;Receba+alertas+de+offline%2Fonline;Sistema+totalmente+customiz%C3%A1vel;Suporte+a+m%C3%BAltiplos+idiomas;Perfeito+para+staff+e+comunidades" />

</div>

## 🚀 Sobre o Bot
O **Downtime Notifier** é um bot de Discord focado em **monitoramento de status**.

Ele permite que você acompanhe quando **usuários ou bots ficam offline, online ou mudam de status**, enviando notificações automáticas e altamente personalizáveis.

> Ideal para servidores que dependem de bots, equipes ou membros específicos.

## ✨ Funcionalidades

### 🔔 Monitoramento de Status
- Acompanhe **usuários ou bots específicos**
- Detecta mudanças:
  - 🟢 Online
  - ⚫ Offline


### 📩 Sistema de Notificações
- Envio automático de mensagens quando o status muda
- Mensagens via:
  - 📢 Canal configurado
  - 💬 Mensagens customizadas
- Suporte a embeds personalizados

### 🎨 Personalização Avançada
- ✏️ Texto customizável
- 🎨 Cor de embed customizável (HEX)
- 🔗 Suporte a imagens e URLs
- 🔘 Botões interativos nas notificações

### 🌍 Multilíngue

O bot possui suporte a múltiplos idiomas:

- 🇧🇷 Português (Brasil)
- 🇺🇸 Inglês
- 🇪🇸 Espanhol
- 🇫🇷 Francês
- 🇷🇺 Russo


### ⚙️ Sistema Seguro
- Sanitização de inputs
- Validação de:
  - URLs
  - Cores HEX
- Tratamento de erros robusto

## 📋 Comandos

### 🔧 `/notificar`
Comando principal para gerenciar notificações.

#### ➕ Ativar monitoramento
```

/notificar ativar usuario:@usuario

```

#### ❌ Desativar monitoramento
```

/notificar desativar usuario:@usuario

```

#### ⚙️ Configurar notificações
- Mensagem personalizada
- Canal de envio
- Cor do embed
- Botões

---

### ℹ️ Outros comandos

| Comando | Descrição |
|--------|----------|
| `/ping` | Verifica latência do bot |
| `/botinfo` | Informações do bot |
| `/help` | Lista de comandos |
| `/invite` | Link de convite |

---

## ⚡ Como Funciona

1. Você ativa o monitoramento de um usuário/bot  
2. O bot escuta eventos de presença (`presenceUpdate`)  
3. Quando há mudança de status:
   - Ele processa os dados
   - Aplica placeholders
   - Envia uma notificação automática  

## 🧠 Sistema de Placeholders

Você pode usar variáveis dinâmicas nas mensagens:

| Placeholder | Descrição |
|------------|----------|
| `{user}` | Nome do usuário |
| `{status}` | Novo status |
| `{old_status}` | Status anterior |
| `{time}` | Horário da mudança |

## 🛠️ Tecnologias
- **Node.js**
- **discord.js**
- Sistema modular de comandos
- Eventos customizados
- Banco de dados interno


## 📊 Casos de Uso

* 🛠️ Monitorar bots importantes do servidor
* 👮 Staff: saber quando membros ficam online/offline
* 🤖 Monitoramento de uptime
* 📡 Alertas automáticos para sistemas externos

## 🤝 Contribuindo
* Sugira ideias
* Reporte bugs


## 👨‍💻 Desenvolvedor
Feito por:
**@jaya.l**


## 📜 Licença

Este projeto é privado/proprietário.
Uso sujeito aos termos definidos pelo desenvolvedor.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,50:6366f1,100:0ea5e9&height=120&section=footer&text=Downtime%20Notifier&fontSize=24&fontColor=ffffff&fontAlignY=65&animation=fadeIn" width="100%"/>

</div>
