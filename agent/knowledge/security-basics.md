# Fundamentos de Segurança da Informação

Arquivo de conhecimento base para apoiar o agente nas análises de vulnerabilidade.

## Conceitos Essenciais
- **Vulnerabilidade:** fraqueza em código, configuração, sistema ou processo que pode ser explorada.
- **Ameaça:** evento, agente ou técnica capaz de explorar uma vulnerabilidade e causar dano.
- **Risco:** combinação entre a **probabilidade** de uma ameaça explorar uma vulnerabilidade e o **impacto** resultante.

## Tríade CIA
- **Confidencialidade:** garantir que apenas pessoas autorizadas acessem a informação.
- **Integridade:** garantir que os dados não sejam alterados ou corrompidos sem autorização.
- **Disponibilidade:** garantir que sistemas e dados estejam acessíveis quando necessários.

## Boas Práticas Defensivas
- **Em código (AppSec):** usar consultas parametrizadas (*prepared statements*) para evitar SQL Injection, validar e sanitizar entradas do usuário e aplicar o princípio do menor privilégio.
- **Em infraestrutura:** manter sistemas atualizados, fechar portas desnecessárias, usar firewall e autenticação por chave em vez de senhas fracas.
- **No processo:** testar mudanças em ambiente isolado (laboratório) e revalidar após aplicar qualquer correção.
