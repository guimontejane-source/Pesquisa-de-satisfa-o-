excelente = 0
bom = 0
ruim = 0

for i in range(1, 51):
    print(f"\nEntrevistado {i}")

    nome = input("Digite o nome: ")
    idade = int(input("Digite a idade: "))

    print("\nComo você avalia o atendimento prestado?")
    print("1 - EXCELENTE")
    print("2 - BOM")
    print("3 - RUIM")

    opiniao = int(input("Digite sua resposta: "))

    if opiniao == 1:
        excelente += 1
    elif opiniao == 2:
        bom += 1
    elif opiniao == 3:
        ruim += 1
    else:
        print("Opção inválida!")

print("\nRESULTADO DA PESQUISA")
print("Quantidade de EXCELENTE:", excelente)
print("Quantidade de BOM:", bom)
print("Quantidade de RUIM:", ruim)