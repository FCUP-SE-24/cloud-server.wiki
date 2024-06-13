# Documentação do Servidor Flask

## Introdução

Este servidor Flask é responsável por processar pedidos entre uma aplicação móvel e um Raspberry Pi, facilitando a comunicação e execução de diversas operações relacionadas a um sistema de alimentação automatizado á distância. O servidor possui múltiplos endpoints que permitem a interação tanto com a aplicação quanto com o Raspberry Pi.

## Bibliotecas Utilizadas

- `Flask`: Framework para a criação de aplicações web.
- `flask_restful`: Extensão para a criação de APIs RESTful com Flask.
- `requests`: Biblioteca para realizar requisições HTTP.
- `json`: Biblioteca para manipulação de dados JSON.
- `threading`: Biblioteca para execução de operações em paralelo.
- `time`: Biblioteca para manipulação de tempo.

## Inicialização

A aplicação Flask é inicializada com a criação de um objeto `Flask` e um objeto `Api` do `flask_restful`. Variáveis globais são usadas para armazenar o estado e dados compartilhados entre diferentes partes da aplicação.

## Endpoints e Funcionalidades

### 1. Gestão de Tigelas

#### Obter Lista de Tigelas
- **Endpoint**: `/get_bowls_list`
- **Método**: `GET`
- **Descrição**: Solicita a lista de tigelas disponíveis. A aplicação espera até que os dados estejam prontos e, em seguida, retorna a lista.

#### Enviar Lista de Tigelas
- **Endpoint**: `/send_bowls_list`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe a lista de tigelas do Raspberry Pi e sinaliza que os dados foram recebidos.

### 2. Meta Diária

#### Obter Meta Diária
- **Endpoint**: `/get_daily_goal`
- **Método**: `GET`
- **Descrição**: Solicita a meta diária de uma tigela específica.

#### Enviar Meta Diária
- **Endpoint**: `/send_daily_goal`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe a meta diária do Raspberry Pi e sinaliza que os dados foram recebidos.

### 3. Quantidade de Comida

#### Obter Quantidade de Comida
- **Endpoint**: `/get_food_amount`
- **Método**: `GET`
- **Descrição**: Solicita a quantidade de comida disponível em uma tigela específica.

#### Enviar Quantidade de Comida
- **Endpoint**: `/send_food_amount`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe a quantidade de comida do Raspberry Pi e sinaliza que os dados foram recebidos.

### 4. Último Horário de Alimentação

#### Obter Último Horário de Alimentação
- **Endpoint**: `/get_last_feeding_time`
- **Método**: `GET`
- **Descrição**: Solicita o último horário de alimentação de uma tigela específica.

#### Enviar Último Horário de Alimentação
- **Endpoint**: `/send_last_feeding_time`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe o último horário de alimentação do Raspberry Pi e sinaliza que os dados foram recebidos.

### 5. Peso da Tigela

#### Obter Peso da comida na Tigela
- **Endpoint**: `/get_bowl_weight`
- **Método**: `GET`
- **Descrição**: Solicita o peso atual da comida de uma tigela específica. A aplicação espera até que os dados estejam prontos e, em seguida, retorna os mesmos.

#### Enviar Peso da Tigela
- **Endpoint**: `/send_bowl_weight`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe o peso da tigela do Raspberry Pi e sinaliza que os dados foram recebidos.

### 6. Contagem de Arduinos

#### Obter Contagem de Arduinos
- **Endpoint**: `/get_undefined_count`
- **Método**: `GET`
- **Descrição**: Solicita o número de Arduinos disponíveis.

#### Enviar Contagem de Arduinos
- **Endpoint**: `/send_arduinos_count`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe a contagem de Arduinos do Raspberry Pi e sinaliza que os dados foram recebidos.

### 7. Definir Meta Diária

#### Definir Meta Diária
- **Endpoint**: `/set_daily_goal`
- **Método**: `POST`
- **Descrição**: Define a meta diária para uma tigela específica.

#### RPI Definir Meta Diária
- **Endpoint**: `/rpi_set_daily_goal`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe a meta diária definida pelo Raspberry Pi e sinaliza que os dados foram recebidos.

### 8. Definir Horário de Alimentação

#### Definir Horário de Alimentação
- **Endpoint**: `/set_feeding_time`
- **Método**: `POST`
- **Descrição**: Define o horário de alimentação para uma tigela específica.

#### RPI Definir Horário de Alimentação
- **Endpoint**: `/rpi_set_feeding_time`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe o horário de alimentação definido pelo Raspberry Pi e sinaliza que os dados foram recebidos.

### 9. Controle do Motor

#### Controlar Motor
- **Endpoint**: `/control_motor`
- **Método**: `POST`
- **Descrição**: Controla o estado do motor para uma tigela específica.

#### Enviar Controle do Motor
- **Endpoint**: `/send_control_motor`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe o estado do motor do Raspberry Pi e sinaliza que os dados foram recebidos.

### 10. Redefinir Tigela

#### Redefinir Tigela
- **Endpoint**: `/reset_bowl`
- **Método**: `POST`
- **Descrição**: Redefine o peso de uma tigela específica.

#### Enviar Redefinição de Tigela
- **Endpoint**: `/send_reset_bowl`
- **Método**: `GET`, `POST`
- **Descrição**: Recebe a redefinição de peso da tigela do Raspberry Pi e sinaliza que os dados foram recebidos.

## Execução

A aplicação é executada no host `0.0.0.0` na porta `5000`, com o modo de depuração ativado.

```python
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True) 
```

### Passos para Instalação e Execução

1. **Instalar as Dependências**

   Executar os seguintes comandos para instalar as dependências necessárias:
   ```bash
   pip install Flask flask_restful requests
   ```
2. **Executar o Servidor**

   Execute o script `server.py`, na pasta onde o script estiver localizado:
   ```bash
   python server.py
   ```

## Conclusão

Este servidor Flask facilita a comunicação e controle de um sistema de alimentação automatizado, fornecendo endpoints para interagir com a base de dados e os dispositivos conectados. As operações incluem a gestão de tigelas, definição de metas diárias, controle de quantidade de comida, registro de horários de alimentação, entre outras.