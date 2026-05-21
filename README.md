# 📚 Livraria Magento

Este é um projecto de comércio de livros electrónicos baseado na plataforma **Magento 2 (versão 2.4.7+)**, desenvolvido como parte de um ambiente de aprendizado e desenvolvimento colectivo.

---

##  Requisitos de Sistema (Ambiente Local)

Para garantir a compatibilidade e o funcionamento correcto da aplicação entre diferentes membros da equipa, certifique-se de que a sua máquina possui os seguintes requisitos:

*   **PHP:** Versão 8.3 (Global ou CLI)
*   **Base de Dados:** MySQL ou MariaDB (via XAMPP ou Nativo)
*   **Motor de Busca:** OpenSearch (rodando localmente ou via Container Docker)
*   **Gerenciador de Dependências:** Composer 2.x
*   **Controlo de Versão:** Git 2.x

---

##  Arquitectura e Políticas do Repositório

Para evitar conflitos de ambiente entre diferentes sistemas operacionais (Windows, Linux, macOS), este repositório adota as seguintes regras de governança de código:

1.  **Pasta `vendor/` Omitida:** Toda a camada de dependências de terceiros e o *Magento Framework* estão listados no `.gitignore`. Cada programador deve descarregar os binários compatíveis com o seu próprio sistema operacional.
2.  **Isolamento de Credenciais:** O arquivo `app/etc/env.php` **nunca** é enviado para o GitHub. Ele contém chaves de criptografia e senhas locais que pertencem exclusivamente ao computador que está executando o código.

---

##  Como Rodar o Projeto Após o Clone

Se acabou de clonar este repositório para a sua máquina, siga o passo a passo abaixo para levantar o ambiente:

### 1. Instalar as Dependências do PHP
Navegue até a pasta raiz do projeto no seu terminal e execute o Composer para reconstruir a pasta `vendor/`:
```bash
php -d memory_limit=-1 composer.phar install
```
*(Nota: O uso da flag `memory_limit=-1` é obrigatório para evitar o estouro de memória RAM do PHP durante a leitura dos pacotes do Magento).*

### 2. Inicializar o Motor de Busca (OpenSearch)
O Magento exige o OpenSearch ativo. Se utiliza o **Docker**, pode levantar o serviço rapidamente desativando o plugin de segurança para o ambiente de desenvolvimento local com o seguinte comando:
```bash
docker run -d -p 9200:9200 -p 9600:9600 -e "discovery.type=single-node" -e "DISABLE_SECURITY_PLUGIN=true" --name opensearch-magento opensearchproject/opensearch:latest
```

### 3. Configurar a Base de Dados
1. Abra o seu gerenciador de banco de dados (ex: phpMyAdmin).
2. Crie um banco de dados vazio chamado `livraria_magento` com a colação `utf8mb4_general_ci`.

### 4. Executar o Instalador Local
Execute o comando de instalação no seu terminal ajustando os parâmetros (`--base-url`, `--db-host`, `--db-user`, `--db-password`) de acordo com as configurações da sua máquina local:

```bash (executar como admin)
php bin/magento setup:install \
--base-url=http://localhost:8080/ \
--db-host=127.0.0.1 \
--db-name=livraria_magento \
--db-user=root \
--db-password="" \
--admin-firstname=Admin \
--admin-lastname=Magento \
--admin-email=admin@livraria.com \
--admin-user=admin \
--admin-password=Magento@123 \
--language=pt_PT \
--currency=MZN \
--timezone=Africa/Maputo \
--use-rewrites=1 \
--search-engine=opensearch \
--opensearch-host=127.0.0.1 \
--opensearch-port=9200
```
*(Se estiver utilizando o Windows PowerShell, lembre-se de substituir as barras invertidas `\` do comando acima por crases `` ` ``).*

---

## ⚠️ Notas de Resolução de Problemas (Apenas para Usuários de Windows)

O Magento 2 foi projetado nativamente para servidores Linux. Se estiver desenvolvendo diretamente no Windows (sem Docker), a instalação pode falhar devido à incompatibilidade de barras de diretório (`\` vs `/`). Caso encontre erros, aplique as seguintes correções manuais na sua pasta local:

*   **Erro `Wrong file` em `Gd2.php`:** Vá em `vendor/magento/framework/Image/Adapter/Gd2.php`, localize a função `validateURLScheme` e adicione a verificação de arquivo físico (`&& !file_exists($filename)`) na condição de retorno falso.
*   **Erro `Invalid template file` em `Validator.php`:** Vá em `vendor/magento/framework/View/Element/Template/File/Validator.php`, localize a função `isPathInDirectories` e certifique-se de aplicar um `str_replace('\\', '/', $directory)` para normalizar as barras antes da comparação de caminhos.

---

## 🌐 Inicialização do Servidor de Desenvolvimento

Para rodar a aplicação utilizando o servidor embutido do PHP, execute o comando abaixo dentro da pasta pública (**`pub/`**):
```bash
php -S localhost:8080 ../phpserver/router.php
```
Aceda à loja através do endereço `http://localhost:8080/`.
