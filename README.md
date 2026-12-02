# CradleSoft - Site Institucional

Site estático (HTML, CSS e JavaScript) da CradleSoft: apresentação corporativa, serviços e landing page do ERP Finance.

## Estrutura

```
index.html      página principal
obrigado.html   página de retorno do formulário de contato
styles.css      estilos
favicon.ico     ícone da aba do navegador
assets/         imagens (logos e ícones)
```

## Publicação

Publicado no GitHub Pages em https://cradlesoft.com.br (`www` redireciona para o domínio sem www).

- Cada push na `main` roda o workflow `.github/workflows/pages.yml`, que publica só `index.html`, `obrigado.html`, `styles.css`, `favicon.ico` e a pasta `assets/`. Para incluir um arquivo novo no site, adicione-o ao passo "Montar pasta do site" do workflow.
- O HTTPS é emitido e renovado pelo GitHub. O domínio está configurado em Settings > Pages.
- DNS (Registro.br): registros A do apex para os IPs do GitHub Pages (185.199.108.153 a 185.199.111.153) e CNAME `www` para `cradlesoftware.github.io`.
- O formulário de contato usa o formsubmit.co e volta para `obrigado.html`.

O site antigo ficava na OCI (Nginx) e vinha do repositório `crd-site`, hoje arquivado.
