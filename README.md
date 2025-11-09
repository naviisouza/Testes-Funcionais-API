# Testes Funcionais com API REST Pública - GoRest

## ✅ API Escolhida

- **Nome:** GoRest
- **Link da API:** https://gorest.co.in/public/v2
- **Documentação:** https://gorest.co.in

## 📌 Endpoints Utilizados

- `/users` → criação, leitura, atualização e exclusão de usuários
- `/posts` → criação de posts vinculados a usuários
- `/comments` → leitura de comentários públicos

## 🧪 Testes Implementados

### 🔹 Verificação de códigos de status HTTP
- 201 para criação
- 200 para leitura e atualização
- 204 para exclusão
- 422 para dados inválidos
- 404 para recursos inexistentes
- 405 para métodos não permitidos

### 🔹 Validação do corpo da resposta
- Verificação de campos como `id`, `name`, `email`, `title`, `body`, `message`

### 🔹 Testes com dados válidos
- Criação de usuário com dados completos
- Criação de post com `user_id` válido
- Leitura de comentários públicos

### 🔹 Testes com dados inválidos
- E-mail malformado
- Gênero e status inválidos
- Post sem título
- Post com `user_id` inexistente
- Comentário com ID inexistente

### 🔹 Teste de fluxo completo
1. Criar usuário
2. Buscar usuário
3. Atualizar usuário
4. Deletar usuário

## 🛠️ Ferramenta Utilizada

- Postman (Collection v2.1)
- Variáveis de ambiente: `token`, `userId`

## 📦 Arquivos incluídos

- `GoRest-Testes-Funcionais.postman_collection.json`
- `GoRest Env.postman_environment.json`
- `README.md`
