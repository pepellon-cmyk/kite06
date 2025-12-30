````markdown
# Kite for Life — App de Avaliação de Desempenho (protótipo)

Atualizações recentes:
- Permissões por papel (roles): 'editor' e 'reader'.
  - editor: pode adicionar/editar/importar, alterar/salvar pesos, resetar o DB.
  - reader: acesso somente leitura (pode ver Dashboard/Lista/Radar e exportar CSV).
- Dois usuários padrão criados automaticamente na primeira execução:
  - editor / editor  (papel: editor)
  - leitor / leitor   (papel: reader)
- Use o script `create_user.py` para criar/alterar usuários e definir papeis.

Como executar
1. Crie e ative um ambiente virtual:
   - python -m venv .venv
   - source .venv/bin/activate (Linux/macOS) ou .venv\\Scripts\\activate (Windows)
2. Instale dependências:
   - pip install -r requirements.txt
3. (Opcional) Crie/edite usuário:
   - python create_user.py
   - Informe usuário, senha e papel (editor/reader).
4. Rode o app:
   - streamlit run app.py

Observações de segurança
- Este protótipo usa autenticação local simples com arquivo `users.json` contendo hash SHA-256 das senhas.
- Não use este método em produção sem melhorias de segurança (HTTPS, armazenamento seguro de senhas, etc).

Se quiser, eu posso:
- Forçar troca de senha do usuário padrão no primeiro acesso;
- Implementar níveis intermediários (ex.: avaliador, administrador);
- Integrar login via Google (OAuth) para produção.