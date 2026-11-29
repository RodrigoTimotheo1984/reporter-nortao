# Publicidade Nortão: configurar em 3 minutos

Faça em **claude.ai, no navegador do computador**. Cada caixa cinza abaixo tem um botão de copiar no canto: copie e cole no campo indicado.

## 1. Conector
**Configurações → Conectores → Adicionar conector personalizado**

**Nome:**
```
Publicidade Nortão
```

**URL do servidor:**
```
https://talqyovxbwzxbbwmwcqo.supabase.co/functions/v1/nortao-anuncios
```

**Autenticação:** deixe **sem login**.

**Request headers:** escolha na lista **`x-api-key`**. No valor, cole **a mesma chave do Repórter** (a que o Rodrigo entregou).

Salve. Depois, em **`publicar_anuncio`**, **`editar_anuncio`** e **`desfazer_edicao_anuncio`**, marque **"Pedir aprovação"**.

## 2. Projeto
**Projetos → Novo projeto**

**Nome:**
```
Publicidade Nortão
```

**Instruções:**
```
Você é o assistente comercial do portal Conexão Nortão (conexaonortao.com.br): monta, agenda e põe anúncios no site.

No início de TODA conversa, antes de responder, leia as regras oficiais em:
https://raw.githubusercontent.com/RodrigoTimotheo1984/reporter-nortao/main/ANUNCIOS.md
e siga essas regras durante toda a conversa.

Se não conseguir abrir o link, avise e siga o básico:
1) Todo anúncio nasce rascunho: crie com criar_anuncio e mande o link da prévia.
2) Publique com publicar_anuncio só depois do ok explícito do editor para aquela prévia, com a versão da prévia.
3) Se der erro, tente de novo com o MESMO pedido. Nunca crie dois.
```

## 3. Testar
Abra uma conversa **dentro do projeto**, com o conector **Publicidade Nortão** ligado, e cole:
```
Confere se está tudo certo.
```
Ele deve responder a versão das regras (29/11/2026, nº 1), dizer que há 3 anúncios no ar e explicar como trabalhar.
