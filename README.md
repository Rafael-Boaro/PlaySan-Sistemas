# PlaySan Sistemas - Site Institucional

Landing page da PlaySan Sistemas, agência de tecnologia e marketing que ajuda negócios locais a aparecerem no Google e a receberem contatos por WhatsApp, com apresentação dos serviços, pacotes e uma calculadora de retorno estimado.

## Contexto e Problema

Pequenos negócios locais costumam depender de indicação e de perfis desatualizados, sem site, sem ficha organizada no Google e sem uma forma simples de coletar avaliações. A PlaySan atende essa demanda com sites e páginas de venda, otimização do Google Meu Negócio, placas de avaliação com NFC e atendimento automático no WhatsApp.

Este repositório contém o site que apresenta essa oferta e converte o visitante em contato.

## Solução Proposta

Uma página única e estática, sem backend, organizada em seções de venda, cuja ação principal é abrir uma conversa no WhatsApp com uma mensagem específica para cada oferta.

```text
Visitante
  -> Hero (proposta de valor)
  -> Serviços: sites e páginas, Google Meu Negócio, placas NFC de avaliação
  -> Pacotes: Arranque Digital, Presença Completa, Loja Automatizada
  -> Calculadora de retorno estimado
  -> Perguntas frequentes
  -> WhatsApp (link wa.me com texto por pacote)
```

## Problemas Resolvidos e Desafios Técnicos

| Problema ou Desafio | Solução Adotada | Resultado / Benefício |
|---|---|---|
| O visitante precisa entender o retorno do serviço antes de contratar | Calculadora em JavaScript: `leads = buscas x taxa do ramo` e `faturamento = leads x ticket médio`, por tipo de negócio, com aviso de que é simulação | Estimativa imediata e transparente, sem prometer resultado |
| Cada oferta precisa chegar ao comercial com contexto | Links `wa.me` com mensagem diferente por pacote e pelo botão flutuante | O atendimento sabe de qual oferta o contato veio |
| Site precisa abrir rápido no celular e sem dependências de build | HTML único com Tailwind via CDN, menu móvel e botão flutuante | Publicação direta como arquivo estático, sem etapa de build |

## Funcionalidades

- Seções de serviços, pacotes, calculadora e perguntas frequentes.
- Calculadora de retorno por ramo (lanches, clínica, varejo e serviços) e por volume de buscas, com valores animados.
- Menu responsivo e botão flutuante de WhatsApp.
- Metadados de SEO (`title`, `description`), `sitemap.xml`, `robot.txt` e `.htaccess` com redirecionamento HTTPS, compressão e cache.

## Arquitetura e Tecnologias

| Camada | Tecnologia | Papel na Solução |
|---|---|---|
| Marcação e lógica | HTML e JavaScript sem framework | Página única com calculadora e menu |
| Estilo | Tailwind CSS (CDN) | Layout responsivo e tema da marca |
| Ícones e fonte | Font Awesome 6.4 e Inter (Google Fonts) | Identidade visual |
| Publicação | Hospedagem estática ([playsan.vercel.app](https://playsan.vercel.app)) | Entrega do site sem servidor |

## Decisões Técnicas e Trade-offs

- **Tailwind por CDN em vez de build.** Reduz o setup a um único arquivo, mas carrega o compilador do Tailwind no navegador e depende de rede externa. Para produção, o ideal é gerar o CSS em build.
- **Sem backend.** O contato é inteiramente via WhatsApp, o que dispensa formulário e banco, ao custo de não registrar leads em um sistema próprio.

## Instalação e Execução

```bash
git clone https://github.com/Rafael-Boaro/PlaySan-Sistemas.git
cd PlaySan-Sistemas
python3 -m http.server 8000
```

Abra `http://localhost:8000`. No Windows, use `py -m http.server 8000` no PowerShell. Também é possível abrir o `index.html` diretamente no navegador.

## Configuração

O projeto não usa variáveis de ambiente. Os links de WhatsApp usam o número de exemplo `5511999999999`, repetido no `index.html`. Substitua-o pelo número real da empresa antes de divulgar o site.

## Resultados e Limitações Conhecidas

- **Resultados verificados:** a estrutura, a calculadora e os links descritos acima estão no código. As taxas de conversão e os tickets médios da calculadora são premissas fixas no script, e não dados medidos.
- **Limitações conhecidas:**
  - O número de WhatsApp e o telefone do rodapé são valores de exemplo.
  - Os arquivos `robot.txt` (o nome padrão é `robots.txt`), `sitemap.xml` e `.htaccess` contêm linhas de texto fora da sintaxe de cada formato e só têm efeito em hospedagem Apache; na Vercel o `.htaccess` é ignorado. O `sitemap.xml` lista endereços de `playsan.com.br` que não correspondem às seções desta página única.
  - As imagens `loja1.jpg` (cerca de 3,5 MB) e `loja2.jpg` (cerca de 9,8 MB) não estão otimizadas, e há um arquivo `logo.jpeg` solto na raiz além de `assets/logo.png` e `assets/ps.png`.
  - Não há testes automatizados.
