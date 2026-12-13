# Inventario-de-productos
Inventario de productos, valor total, producto mas caro y barato y stock en menos de 5 
"""Sistema de inventario: Gestiona un diccionario de productos donde cada clave es el código
y el valor es otro diccionario con nombre, precio y stock."""

def mostrar_inventario(productos):
    "Muestra todos los productos del inventario."
    print(f"{'Código':<10}{'Nombre':<20}{'Precio':>10}{'Stock':>8}")
    print("-" * 48)
    for codigo, p in productos.items():
        print(f"{codigo:<10}{p['nombre']:<20}{p['precio']:>10.2f}{p['stock']:>8}")
    

def valor_total(productos):
    "Calcula el valor total del inventario."
    return sum(p["precio"] * p["stock"] for p in productos.values())

def producto_mas_caro_y_barato(productos):
    "Obtiene el producto más caro y el más barato."
    mas_caro = max(productos.values(), key=lambda p: p["precio"])
    mas_barato = min(productos.values(), key=lambda p: p["precio"])
    return mas_caro, mas_barato

def stock_bajo(productos):
    "Filtra los productos con stock menor a 5 unidades."
    return [p for p in productos.values() if p["stock"] < 5]

if __name__ == "__main__":
    inventario = {
        "A001": {"nombre": "Laptop", "precio": 15000.00, "stock": 5},
        "A002": {"nombre": "Mouse", "precio": 250.00, "stock": 20},
        "A003": {"nombre": "Teclado", "precio": 450.00, "stock": 3},
        "A004": {"nombre": "Monitor", "precio": 3500.00, "stock": 4},
        "A005": {"nombre": "Bocinas", "precio": 4600.00, "stock": 2},
        "A006": {"nombre": "Audifonos", "precio": 370.00, "stock": 7}
    }

    print("=== INVENTARIO ===")
    print("-" * 48)
    mostrar_inventario(inventario)
    print("-" * 48)
    # 1. Valor total del inventario
    print(f"\nValor total del inventario: ${valor_total(inventario):,.2f}")

    # 2. Producto más caro y más barato
    caro, barato = producto_mas_caro_y_barato(inventario)
    print(f"Producto más caro: {caro['nombre']} (${caro['precio']:,.2f})")
    print(f"Producto más barato: {barato['nombre']} (${barato['precio']:,.2f})")

    # 3. Productos con stock bajo (menos de 5 unidades)
    bajos = stock_bajo(inventario)
    print("\nProductos con stock bajo (< 5 unidades):")
    for p in bajos:
        print(f"- {p['nombre']}: {p['stock']} unidades")
