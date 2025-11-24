# 🏨 Hotel Conforto

## 📖 Sobre o Projeto 
Este projeto foi desenvolvido como parte de trabalhos acadêmicos, cujo objetivo é criar um site responsivo para um hotel utilizando Bootstrap e implementar funcionalidades de reserva com integração ao JSON Server.

## 🎯 Objetivos
- [x] Desenvolver página responsiva com Bootstrap
- [x] Implementar formulário de reservas
- [x] Integrar com JSON Server para persistência de dados
- [x] Criar página administrativa para visualização de reservas

## 🛠️ Tecnologias Usadas
- **HTML5** 
- **CSS3**
- **JavaScript**
- **Bootstrap 5.3**
- **JSON Server**

## 🚀 Como Rodar o Projeto

### Pré-requisitos
- Navegador web
- Node.js instalado
- JSON Server: `npm install -g json-server`

### Passo a Passo

1. **Baixe o projeto**

2. **Inicie o JSON Server**
   
   Abra o terminal na pasta do projeto e execute:
```bash
   json-server --watch reservas.json
```
   
   O servidor será iniciado em: `http://localhost:3000`

3. **Abra o site**
   
   Abra o arquivo `index.html` no navegador.

4. **Teste as reservas**
   - Preencha o formulário na página principal
   - Clique em "Enviar"
   - Abra `reservas.html` para ver todas as reservas

## 📋 Funcionalidades

- ✅ Site responsivo (mobile, tablet, desktop)
- ✅ Formulário de reserva com validação
- ✅ Envio de dados para JSON Server
- ✅ Página administrativa com tabela de reservas
- ✅ Estatísticas de reservas

---

**Versão 1.0** - Projeto acadêmico desenvolvido para Análise de Sistemas