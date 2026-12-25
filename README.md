# Calcular - Calculadora Ecuador / SRI

Calculadora web en un solo archivo para pasar de Subtotal a Total y de Total a Subtotal, con IVA y descuento, pensada para Ecuador.

Abre `subtotal.html` en el navegador. No necesita instalar nada, ni backend, ni build.

## Funcionalidades

### 1. Pestaña: De Subtotal a Total

Ingresas:
- Subtotal
- IVA (%): 0%, 5%, 8%, 12%, 14% o 15% (por defecto 15%)
- Descuento (%): de 0 a 100 (por defecto 0%)

Muestra:
- Monto de IVA
- Monto de descuento
- Total a pagar

Fórmula:
IVA = Subtotal × (IVA% / 100)
Descuento = Subtotal × (Descuento% / 100)
Total = Subtotal + IVA - Descuento
