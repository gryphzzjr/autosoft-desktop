<div align="center">

  <img src="public/banner.png" alt="AutoSoft Banner" width="100%" style="border-radius: 10px; margin-bottom: 20px;">

  # 🚥 AutoSoft Desktop

  **A estrada para a sua nova fase.**

  <p align="center">
    <a href="https://github.com/gryphzzjr/autosoft-desktop/stargazers">
      <img src="https://img.shields.io/github/stars/gryphzzjr/autosoft-desktop?style=for-the-badge&color=8A2BE2&logo=github" alt="Stars">
    </a>
    <a href="https://github.com/gryphzzjr/autosoft-desktop/network/members">
      <img src="https://img.shields.io/github/forks/gryphzzjr/autosoft-desktop?style=for-the-badge&color=8A2BE2&logo=github" alt="Forks">
    </a>
    <a href="https://github.com/gryphzzjr/autosoft-desktop/releases">
      <img src="https://img.shields.io/github/v/release/gryphzzjr/autosoft-desktop?style=for-the-badge&color=00D26A" alt="Version">
    </a>
    <a href="https://github.com/gryphzzjr/autosoft-desktop/blob/main/LICENSE">
      <img src="https://img.shields.io/github/license/gryphzzjr/autosoft-desktop?style=for-the-badge&color=FF4500" alt="License">
    </a>
  </p>

  <p align="center">
    <b>AutoSoft Desktop</b> é a plataforma de gestão de alta performance feita sob medida para autoescolas.<br>
    Desenvolvida em <b>JavaFX</b> com arquitetura moderna, integrada ao <b>Supabase</b> e ao ecossistema de inteligência artificial da <b>Zelt.ai</b>.
  </p>

  ---

</div>

## 📌 Sobre o Projeto

O **AutoSoft Desktop** foi projetado para simplificar e automatizar a rotina operacional e administrativa de autoescolas. Ele permite o gerenciamento completo de alunos, instrutores, agendamento de aulas práticas/teóricas, lançamento de notas e controle de turmas em uma interface fluida, rápida e intuitiva.

> 🚀 **Diferencial:** Integrado nativamente à **Zelt.ai**, permitindo que o sistema envie lembretes automáticos de aulas e confirmações de agendamento diretamente no WhatsApp dos alunos.

---

## 🛠️ Tecnologias Utilizadas

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>💻 Front-end & Desktop</h3>
      <ul>
        <li><b>JavaFX</b> — Interface gráfica moderna e de alto desempenho</li>
        <li><b>Scene Builder</b> — Modelagem visual de layouts FXML</li>
        <li><b>AtlantaFX / CSS3</b> — Estilização e componentes modernos</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ Back-end & Infraestrutura</h3>
      <ul>
        <li><b>Supabase</b> — Autenticação, Banco de Dados (PostgreSQL) e Storage</li>
        <li><b>HttpClient / Ktor</b> — Comunicação assíncrona com APIs REST</li>
        <li><b>Zelt.ai Engine</b> — Automação e IA no WhatsApp</li>
      </ul>
    </td>
  </tr>
</table>

---

## 💻 Recursos Principais

- 📱 **Gestão de Alunos & Matrículas:** Cadastro completo, status do processo de habilitação e controle de documentos.
- 📅 **Agenda Inteligente:** Marcação de aulas práticas e teóricas com instrutores sem conflito de horários.
- 📝 **Simulados & Notas:** Lançamento de resultados de provas teóricas e acompanhamento de desempenho.
- 💬 **Notificações Zelt.ai:** Envio de lembretes automáticos para prevenir faltas dos alunos.
- 🔒 **Controle de Acesso:** Permissões personalizadas para secretárias, diretores e instrutores.

---

## 🎨 Identidade Visual

<div align="center">
  <img src="public/banner.png" alt="AutoSoft UI" width="85%" style="border-radius: 8px;">
</div>

---

## 🚀 Como Executar o Projeto

### Pré-requisitos

* **JDK 17** ou superior instalado
* **Maven** ou **Gradle**
* Conta configurada no **Supabase**

### Passo a Passo

```bash
# 1. Clone o repositório
git clone [https://github.com/gryphzzjr/autosoft-desktop.git](https://github.com/gryphzzjr/autosoft-desktop.git)

# 2. Entre na pasta do projeto
cd autosoft-desktop

# 3. Configure as variáveis de ambiente (.env ou arquivo de propriedades)
# SUPABASE_URL=sua_url_aqui
# SUPABASE_KEY=sua_chave_aqui

# 4. Execute a aplicação via Maven
mvn clean javafx:run
```

### 📦 Estrutura do Repositório

```
autosoft-desktop/
├── src/
│   ├── main/
│   │   ├── java/com/autosoft/      # Regras de negócio, controllers e serviços
│   │   └── resources/
│   │       ├── fxml/              # Layouts das telas (Scene Builder)
│   │       └── styles/            # Estilos CSS
├── public/
│   └── banner.png                 # Banner e ativos visuais do projeto
├── pom.xml                        # Dependências do Maven
└── README.md                      # Documentação do repositório
```

---

<div align='center'>
    <p>Feito com ❤️ pela UrbanSoft • Powered by UrbanSoft</p>
</div>
