# Guia de Deploy no Vercel

Este documento contém instruções passo a passo para fazer deploy do projeto "Eu Quero Dramas" no Vercel.

## 📋 Pré-requisitos

- Conta no [Vercel](https://vercel.com) (pode usar GitHub para login)
- Repositório no GitHub: `https://github.com/codethemesx/eu-quero-dramas`
- Banco de dados MySQL acessível (recomendado: PlanetScale, Supabase ou similar)
- Credenciais do Mercado Pago

## 🚀 Passo 1: Conectar Repositório no Vercel

1. Acesse [vercel.com](https://vercel.com)
2. Clique em **"Add New..."** → **"Project"**
3. Clique em **"Import Git Repository"**
4. Selecione **"GitHub"** e autorize o Vercel
5. Procure por **"eu-quero-dramas"** e clique em **"Import"**

## ⚙️ Passo 2: Configurar Variáveis de Ambiente

Na página de configuração do projeto, vá para **"Environment Variables"** e adicione:

### Banco de Dados
```
DATABASE_URL=mysql://usuario:senha@host:3306/eu-quero-dramas
```

**Exemplo com PlanetScale:**
```
DATABASE_URL=mysql://usuario:senha@aws.connect.psdb.cloud/eu-quero-dramas?sslaccept=strict
```

### Mercado Pago
```
VITE_MERCADO_PAGO_PUBLIC_KEY=APP_USR-xxxxxxxxxxxxxxxx-xxxxxxxx
MERCADO_PAGO_ACCESS_TOKEN=APP_USR-xxxxxxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx-xxxxxxxxxxxxxxxx
```

### JWT Secret
```
JWT_SECRET=sua_chave_secreta_muito_segura_aqui_com_pelo_menos_32_caracteres
```

### Node Environment
```
NODE_ENV=production
```

## 🔧 Passo 3: Configurar Build

Normalmente o Vercel detecta automaticamente, mas verifique:

- **Framework**: Node.js
- **Build Command**: `pnpm install && pnpm build`
- **Start Command**: `pnpm start`
- **Output Directory**: `dist`

Se precisar customizar, crie/edite `vercel.json`:

```json
{
  "buildCommand": "pnpm install && pnpm build",
  "devCommand": "pnpm dev",
  "installCommand": "pnpm install",
  "framework": "other",
  "outputDirectory": "dist"
}
```

## 🌐 Passo 4: Deploy

1. Clique em **"Deploy"**
2. Aguarde o build completar (pode levar 3-5 minutos)
3. Você receberá uma URL como: `https://eu-quero-dramas.vercel.app`

## 🔗 Passo 5: Configurar Webhook do Mercado Pago

Após o deploy estar online:

1. Acesse o painel do Mercado Pago: https://www.mercadopago.com.br/developers/panel
2. Vá para **"Webhooks"** ou **"Notificações"**
3. Adicione uma nova URL:
   ```
   https://seu-dominio.vercel.app/api/webhook/mercadopago
   ```
4. Selecione os eventos:
   - `payment.created`
   - `payment.updated`

## 🔐 Passo 6: Configurar Admin

1. Acesse sua aplicação: `https://seu-dominio.vercel.app`
2. Faça login com:
   - Email: `codethemesx@gmail.com`
   - Senha: `#Tatarav0`
3. Vá para `/admin`
4. Na aba **"Configurações"**, adicione sua chave de acesso do Mercado Pago
5. Salve as configurações

## 🎯 Passo 7: Adicionar Domínio Customizado (Opcional)

1. No Vercel, vá para **"Settings"** → **"Domains"**
2. Clique em **"Add"**
3. Digite seu domínio (ex: `eu-quero-dramas.com`)
4. Siga as instruções de DNS

## 🧪 Testando o Deploy

### Testar Catálogo
- Acesse a página inicial
- Verifique se as novelas aparecem

### Testar Login/Registro
- Crie uma nova conta
- Faça login

### Testar Pagamento
- Adicione uma novela ao carrinho
- Clique em "Pagar"
- Verifique se o QR Code aparece

### Testar Admin
- Faça login como admin
- Verifique o dashboard
- Tente adicionar uma nova novela

## 🐛 Troubleshooting

### Erro: "Database connection failed"
- Verifique se a `DATABASE_URL` está correta
- Certifique-se que o banco está acessível de fora (firewall)
- Teste a conexão localmente primeiro

### Erro: "Build failed"
- Verifique os logs do Vercel
- Certifique-se que todas as dependências estão no `package.json`
- Rode `pnpm build` localmente para testar

### QR Code não aparece
- Verifique se a chave do Mercado Pago está configurada no admin
- Verifique se a chave é a **Public Key** (não o Access Token)

### Webhook não funciona
- Verifique a URL do webhook no painel do MP
- Verifique os logs do Vercel em "Functions"
- Teste manualmente: `curl -X POST https://seu-dominio.vercel.app/api/webhook/mercadopago -H "Content-Type: application/json" -d '{"data":{"id":"123"}}'`

### Erro 502 Bad Gateway
- Pode ser timeout do banco de dados
- Aumente o timeout da conexão
- Verifique se o banco está respondendo

## 📊 Monitoramento

### Logs do Vercel
- Acesse **"Deployments"** → seu deployment → **"Logs"**
- Veja logs em tempo real

### Logs de Função
- Acesse **"Functions"** para ver logs do webhook

### Métricas
- Vá para **"Analytics"** para ver performance

## 🔄 Atualizações

Para fazer deploy de novas mudanças:

1. Faça commit e push para GitHub:
   ```bash
   git add .
   git commit -m "Sua mensagem"
   git push origin main
   ```

2. O Vercel fará deploy automaticamente
3. Acompanhe em **"Deployments"**

## 📞 Suporte

Se encontrar problemas:

1. Verifique os logs do Vercel
2. Teste localmente: `pnpm dev`
3. Verifique a documentação do Mercado Pago
4. Abra uma issue no GitHub

---

**Sucesso no deploy! 🚀**
