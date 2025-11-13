# Calculadora-de-Idade
Calcula a idade de uma pessoa em dias, baseada no ano de nascimento.
from datetime import date

def idade_em_dias(ano_nascimento):
    ano_atual = date.today().year
    idade_anos = ano_atual - ano_nascimento
    idade_dias = idade_anos * 365  # aproximação, sem considerar anos bissextos
    return idade_dias

# Exemplo de uso
ano = int(input("Informe o ano de nascimento: "))
print(f"Sua idade aproximada em dias é: {idade_em_dias(ano)} dias.")
