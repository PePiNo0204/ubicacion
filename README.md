# Práctica de Laboratorio: Mapas y Geolocalización (Bagua)

**Curso:** Programación de Aplicaciones Móviles – VI ciclo  
**Institución:** EPISIS | FISME | UNTRM  

## Descripción
Aplicación móvil desarrollada con Expo (SDK 58) y React Native que muestra un mapa centrado en Bagua, realiza seguimiento de ubicación en primer plano, permite copiar coordenadas al portapapeles, buscar direcciones o pares de coordenadas y visualizar fichas de hospedajes de ejemplo desde un archivo JSON local (`data/hospedajes.bagua.json`).

---

## Preguntas de cierre

### 1. ¿Por qué un mapa puede mostrarse sin permiso y tu posición no?
El mapa solo muestra cartografía pública (calles, terrenos, coordenadas generales) a partir de una región inicial (`BAGUA`), sin acceder a datos privados del usuario. En cambio, la posición del dispositivo es un dato sensible protegido por el sistema operativo; por eso `expo-location` exige solicitar autorización explícita (`requestForegroundPermissionsAsync()`) antes de leer el GPS o la ubicación por red.

### 2. ¿Cuál es la diferencia entre la coordenada del pin y el centro visible del mapa?
La coordenada del pin (`Marker`) representa la ubicación geográfica fija o actual de un objeto (por ejemplo, la posición del teléfono o un hospedaje del JSON). El centro visible del mapa (`region` / `animateToRegion`) es la vista de la cámara que el usuario está mirando en pantalla. Son independientes: el usuario puede mover la cámara libremente o buscar otra dirección sin alterar la ubicación real del marcador del teléfono.

### 3. ¿Qué función convierte una dirección en coordenadas?
La función `Location.geocodeAsync(...)` de `expo-location`, que realiza geocodificación directa enviando el texto de la dirección al servicio del dispositivo y devolviendo una lista de coordenadas (`latitude`, `longitude`).

### 4. ¿Por qué se cancela la suscripción al cerrar la pantalla?
Porque `Location.watchPositionAsync` mantiene un oyente activo recibiendo actualizaciones del GPS/red. Al desmontar el componente, la función de limpieza de `useEffect` llama a `suscripcion?.remove()` (y marca `activo = false`) para liberar recursos, evitar fugas de memoria y no intentar actualizar el estado de una pantalla que ya no existe.

### 5. ¿Qué parte de la app funcionaría sin internet y cuál depende de un proveedor externo?
- **Funciona sin internet:** la lectura del JSON local (`data/hospedajes.bagua.json`), la lógica de la interfaz, el copiado al portapapeles (`expo-clipboard`), la validación de coordenadas numéricas y la lectura básica del chip GPS del teléfono (aunque puede tardar más sin A-GPS).
- **Depende de un proveedor externo (requiere internet):** la descarga de los mosaicos/tiles del mapa en `react-native-maps` y la geocodificación de direcciones mediante `Location.geocodeAsync`.
