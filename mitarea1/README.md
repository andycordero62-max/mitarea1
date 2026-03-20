def filtrar_pares(lista):
    return [n for n in lista if n % 2 == 0]

def main():
    numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    pares = filtrar_pares(numeros)
    print("Números originales:", numeros)
    print("Números pares:", pares)

if __name__ == "__main__":
    main()