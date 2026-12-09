# Ecos

Seu histórico do Spotify como uma discografia pessoal. O Ecos lê o que você ouviu e transforma cada fase da sua vida num disco.

**Abrir o app:** https://gui-maxwell.github.io/ecos/

## O que ele mostra

- **Discografia:** suas fases, cada uma como um disco, com as faixas que marcaram a época.
- **Faixa da vida:** todo o histórico como uma única onda, mês a mês.
- **Máquina do tempo:** qualquer dia, música por música e hora por hora.
- **Biblioteca:** cada música salva, com a data em que salvou, a primeira escuta e quantas vezes tocou.
- **Hábitos:** relógio de 24 horas, dias da semana e curiosidades.

## Duas formas de trazer seus dados

1. **Conectar a conta do Spotify:** traz na hora as curtidas com data, o top do momento e os gêneros.
2. **Carregar o arquivo do Spotify:** em spotify.com/account/privacy, peça o "Histórico de streaming estendido". Quando o e-mail chegar, solte o `.zip` no Ecos.

Também dá para conhecer o app com dados de exemplo.

## Privacidade

Tudo é processado no seu navegador. Seus dados ficam salvos só no seu aparelho e não vão para nenhum servidor. Dá para apagar tudo pela tela "Seus dados".

## Para quem for rodar a própria cópia

O app é um único `index.html`, sem build. Para a conexão com o Spotify:

1. Crie um app em developer.spotify.com/dashboard.
2. Em Redirect URIs, cadastre o endereço exato onde o Ecos está publicado, com a barra no final.
3. Marque Web API e adicione as contas que vão usar em User Management (até 5 no modo de desenvolvimento).
4. Cole o Client ID na tela "Conectar a conta" ou defina `DEFAULT_CID` no código.
