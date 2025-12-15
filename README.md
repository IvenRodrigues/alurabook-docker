# 📚 AluraBook - Dockerized

Este é o projeto **AluraBook**, desenvolvido originalmente durante o curso de Responsividade da Alura, e agora **containerizado** para rodar em qualquer ambiente Linux/Windows.

## 🛠 Tecnologias Utilizadas
- **HTML5 & CSS3**: Para a estrutura e estilização responsiva.
- **Docker**: Para criação da imagem e isolamento do ambiente.
- **Nginx (Alpine)**: Servidor web de alta performance.

## 🐳 Como rodar este projeto com Docker

### 1. Construir a Imagem
```bash
docker build -t alurabook-v1 .
docker run -d -p 8081:80 alurabook-v1
