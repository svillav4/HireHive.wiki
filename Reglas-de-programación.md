# 1. Reglas para Views
- Uso de Class-Based Views (CBV): Siempre que sea posible, se deben utilizar vistas basadas en clases (CBV) en lugar de vistas basadas en funciones (FBV) para mayor reutilización y claridad.
- Autenticación: Las vistas que requieran autenticación deben usar LoginRequiredMixin.

# 2. Reglas para Modelos
- Para opciones predefinidas, usar choices en lugar de valores de texto.
- Definir __str__ en cada modelo para facilitar la representación de objetos.

# 3. Reglas para Templates
- Extender siempre de base.html para mantener la coherencia en el diseño.
- Todas las rutas de imágenes, estilos y scripts deben pasar por {% static %}.
- Evitar consultas en templates: No usar {{ object.related_set.all }} en los templates. En su lugar, pasar los datos desde la vista.

# 4. Reglas para URLs
- Cada URL debe estar asociada a una vista (View).
- No usar rutas "hardcoded" en templates: Se deben usar {% url 'nombre_de_la_vista' %}.

