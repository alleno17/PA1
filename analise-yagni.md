# YAGNI

## Atributos desnecessários para a classe Usuario PRESENTEMENTE:

- 'id': desnecessário para cadastrar, login ou listar usuários.
- 'data_cadastro': removido por não ser utilizado pelos requisitos atuais.
- 'ultimo_login': não afeta o login de maneira necessária.
- 'perfil': requisito de gerenciamento de perfil foi removido.
- 'permissoes': requisito de gerenciamento de permissoes foi removido.
- 'configuracoes': não há necessidade de personalização de configuração.
- 'historico_logins': não precisa existir para o login funcionar.
- 'foto_perfil_url': não existe nos requisitos atuais.
- 'telefone', 'endereco', 'empresa', 'cargo', 'departamento': nenhum é necessário ATUALMENTE.

## Métodos desnecessários da classe Usuario:

- `_gerar_id()`
- `adicionar_permissao()`
- `remover_permissao()`
- `tem_permissao()`
- `atualizar_configuracao()`
- `registrar_login()`
- `exportar_json()`
- `exportar_xml()`
- `atualizar_foto_perfil()`
- `atualizar_dados_profissionais()`

Tais métodos implementavam funcionalidades que poderiam ser úteis no futuro, mas não apresentavam uso prático atualmente.

## Métodos desnecessários da classe GerenciadorUsuarios

- `_atualizar_cache()`
- `buscar_por_id()`
- `buscar_por_perfil()`
- `buscar_por_permissao()`
- `exportar_todos_json()`
- `importar_usuarios_json()`
- `gerar_relatorio_atividade()`

Tais métodos adicionavam complexidade desnecessária, sem atender aos requisitos pedidos.

## Princípio YAGNI 

"You Aren't Gonna Need It" preza o foco no presente e o que é útil apenas agora, removendo funcionalidades que adicionam complexidade desnecessária. Dessa forma, o seguinte foi mantido para a simplificação do código funcional:

- cadastrar usuários
- fazer login
- listar usuários
- validar a senha
- impedir o cadastro de emails duplicados