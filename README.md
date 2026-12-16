# Precifica Brasil: regras publicadas

Pacote de regras tributárias usado pelo app Precifica Brasil, publicado aqui para o app se
atualizar sem reinstalar.

- `regras/pacote.json`: as regras, cada uma com fonte, vigência e status (V conferida, S a confirmar, P pendente).
- `regras/manifesto.json`: versão, SHA-256 e assinatura Ed25519 do pacote.
- `regras/chave-publica.pem`: chave pública que confere a assinatura.
- `aprender/aprender.json` e `aprender/manifesto.json`: conteúdo da aba Aprender, assinado com a mesma chave. Cada fato traz a fonte e a data de conferência.
- `vitrine/vitrine.json` e `vitrine/manifesto.json`: produtos da seção "Conheça a WAIONER", assinados com a mesma chave. Links só https, sem identificar quem clica.

O app só usa um pacote baixado daqui se a assinatura conferir com a chave embutida nele.
Não edite estes arquivos à mão: eles são gerados, assinados e publicados automaticamente
pelo workflow "Publicar regras" do repositório do app.

Conteúdo educativo. Não substitui a orientação de um contador.
