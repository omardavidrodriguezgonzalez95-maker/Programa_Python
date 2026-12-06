# Programa_Python
# Curso: Fundamentos de Programación (213022)
# Actividad: Fase 5 - Evaluación Final POA
# Problema 2: Gestión de menú de restaurante y aplicación de promociones

def calcular_precio_final(
    categoria_producto, precio_base, categoria_objetivo, umbral_precio
):
    """Calcula el precio final de un producto aplicando un 15% de descuento

    si pertenece a la categoría objetivo y supera el umbral establecido.
    """
    porcentaje_descuento = 0.15

    # Evaluación de ambas condiciones requeridas por la lógica de negocio
    if (
        categoria_producto.lower() == categoria_objetivo.lower()
        and precio_base > umbral_precio
    ):
        descuento = precio_base * porcentaje_descuento
        precio_final = precio_base - descuento
    else:
        precio_final = precio_base

    return precio_final


def mostrar_menu_con_promocion(matriz_menu, categoria_objetivo, umbral_precio):
    """Recorre la matriz del menú y muestra el nombre, precio base y precio final

    de cada producto.
    """
    print("=" * 72)
    print(f"REPORTE DE PRECIOS DEL MENÚ")
    print(
        f"Promoción activa: 15% de descuento en '{categoria_objetivo}' mayores a ${umbral_precio:,.2f}"
    )
    print("=" * 72)
    print(
        f"{'PRODUCTO':<25} {'CATEGORÍA':<16} {'PRECIO BASE':>13} {'PRECIO FINAL':>14}"
    )
    print("-" * 72)

    # Estructura repetitiva para recorrer cada fila de la matriz
    for producto in matriz_menu:
        nombre = producto[0]
        categoria = producto[1]
        precio_base = producto[2]

        # Llamado a la función modular
        precio_final = calcular_precio_final(
            categoria, precio_base, categoria_objetivo, umbral_precio
        )

        # Indicador visual si aplicó descuento
        estado = " *" if precio_final < precio_base else ""

        print(
            f"{nombre:<25} {categoria:<16} ${precio_base:>11,.2f} ${precio_final:>12,.2f}{estado}"
        )

    print("-" * 72)
    print("* Productos con descuento del 15% aplicado.\n")


def main():
    # 1. Matriz con al menos 6 productos: [Nombre del producto, Categoría, Precio base]
    menu_restaurante = [
        ["Bandeja Paisa", "Platos Fuertes", 38000.0],
        ["Ajiaco Santafereño", "Platos Fuertes", 28000.0],
        ["Pechuga a la Plancha", "Platos Fuertes", 24000.0],
        ["Limonada de Coco", "Bebidas", 11000.0],
        ["Jugo Natural en Agua", "Bebidas", 7000.0],
        ["Cheesecake de Maracuyá", "Postres", 14500.0],
        ["Patacones con Hogao", "Entradas", 12000.0],    ]

    # 2. Definición de parámetros de la promoción
    categoria_objetivo = "Platos Fuertes"
    umbral_precio = 25000.0

    # 3. Ejecución y salida de resultados
    mostrar_menu_con_promocion(
        menu_restaurante, categoria_objetivo, umbral_precio
    )


# Punto de entrada del programa
if __name__ == "__main__":
    main()
