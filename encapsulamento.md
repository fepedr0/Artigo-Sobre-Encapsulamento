# Encapsulamento

Mecanismo para manter dados protegidos, limitando o acesso, mostrar apenas o essencial.
Bem significado para evitar erros e garantir a segurança. 🔒

## Exemplo
1. Utilizando carro para compreensão:
   ```pwsh
   Por exemplo no carro, quando dirigimos, nós usamos o volante, pedais, olhamos o painel, porém não precisamos saber como funciona as válvulas, pitões, bielas, ou sistemas elétrico do carro para saber dirigir.
   ```
2. Usando o computador:
   ```pwsh
   No computador, quando usamos, clicamos nos ícones, abrimos programas, digitamos e navegamos na internet, porém não precisamos saber como funciona o processador, memória RAM, placa-mãe ou os circuitos internos para usar o computador.
   ```
## Como utilizar
Em python
 ```pwsh
   #O código abaixo é de um jogo de rpg, que estou utilizando para aprender python.

   class Ladrao(Personagem):
    def __init__(self, nome, pequeno, forca, pardo, capuz_preto, calca_preta, adaga, energia):
        super().__init__(nome, energia, forca)
        self.__pequeno = pequeno      # privado, controle interno
        self.__pardo = pardo          # privado, controle interno
        self.capuz_preto = capuz_preto  # público, pode acessar direto
        self.calca_preta = calca_preta  # público, pode acessar direto
        self.__adaga = adaga           # privado, acesso controlado
   ```
Então no python nós utilizamos dois uderlines (double underscore), antes do nome de um atributo encapsular (proteger), o público/usuários não pode acessar diretamente à classe.

## Conclusão
O Encapsulamento é muito importante para a programação orientada a objetos (POO), pois protege os dados internos de uma classe, evitando que sejam alterados de forma indevida.
1. Facilita na manutenção porque as mudanças internas da classe não alteram os restante de um programa.
2. Aumenta a confiabilidade do sistema, tornando o comportamento do objeto mais previsível.

