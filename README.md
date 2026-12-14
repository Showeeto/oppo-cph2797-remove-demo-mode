OPPO Find X9 CPH2797: salir del modo tienda y recuperar el restablecimiento

Procedimiento comprobado el 14 de diciembre de 2026 en una unidad **OPPO Find X9 CPH2797 / CPH2797EEA**. Tras aplicar los cambios y restablecer desde Ajustes, el teléfono mostró la configuración inicial normal y dejó de lanzar la demostración al apagarse la pantalla.

La versión exacta del firmware no quedó registrada en esta guía. No se garantiza el mismo resultado en otros modelos o versiones.

## Requisitos

- Dispositivo propio o autorización de su propietario.
- Acceso root funcional y conexión ADB autorizada.
- Copia externa de los datos que se quieran conservar: el restablecimiento final los borra.

En este caso se utilizó root temporal con Shark y KernelSU. Esta guía no describe cómo obtenerlo ni garantiza la compatibilidad de esas herramientas. El root temporal se perdió al reiniciar.

## Síntoma y causa localizada

Ajustes impedía restablecer mostrando «No disponible en demo mode».

No había políticas de administrador ni restricciones de usuario activas. Al analizar el APK de Ajustes del dispositivo, se encontró esta cadena de comprobaciones:

```text
MasterClearPreferenceController.saleModeDisableMasterClear
  -> FeatureOptions.isSellModeVersion
  -> SysFeatureUtils.isSellModeVersion
  -> OplusFeatureConfigManager.hasFeature("oplus.software.pms_sellmode")
```

La función aparecía en `/data/system/oplus_persist_features.xml`:

```xml
<feature name="oplus.software.pms_sellmode" />
```

También existía el ajuste seguro `oplus.software.pms_sellmode` con valor `1`.

## Procedimiento realizado

Los comandos siguientes se ejecutan desde un PC con ADB. No continuar si los archivos o valores no coinciden con los descritos.

### 1. Confirmar root y guardar los originales

```sh
adb shell
su
id
```

`id` debe mostrar `uid=0(root)`.

Examinar las marcas y crear respaldos con nombres que todavía no existan:

```sh
cat /data/system/oplus_persist_features.xml
settings get secure oplus.software.pms_sellmode
cp -p /data/system/oplus_persist_features.xml /data/system/oplus_persist_features.xml.backup
```

Anotar el valor original del ajuste y guardar también una copia del archivo fuera del teléfono. Un restablecimiento puede eliminar las copias guardadas en `/data`.

### 2. Marcador de demostración

En esta unidad también existía el archivo vacío:

```text
/data/format_unclear/screensavers/sale_mode.fea
```

Se respaldó y renombró conservando el original:

```sh
mv /data/format_unclear/screensavers/sale_mode.fea /data/format_unclear/screensavers/sale_mode.fea.backup
```

Comprobar antes que el destino no existe para no sobrescribirlo.

**Este cambio por sí solo no resolvió el bloqueo, ni tras reiniciar.** Seguía aplicado cuando se realizaron los pasos siguientes; no se ha demostrado que sea prescindible.

### 3. Desactivar las marcas persistentes

Eliminar únicamente la línea de `pms_sellmode` del XML. En el archivo comprobado, esa entrada ocupaba una línea independiente. El comando siguiente solo es apropiado si se ha verificado esa estructura:

```sh
sed -i /pms_sellmode/d /data/system/oplus_persist_features.xml
chown system:system /data/system/oplus_persist_features.xml
chmod 600 /data/system/oplus_persist_features.xml
restorecon /data/system/oplus_persist_features.xml
settings put secure oplus.software.pms_sellmode 0
sync
```

No borrar el XML completo: contiene otras funciones del dispositivo. En esta unidad, el propietario original era `system:system` y los permisos eran `600`; comprobar los originales en cada caso.

Verificar antes de reiniciar:

```sh
cat /data/system/oplus_persist_features.xml
settings get secure oplus.software.pms_sellmode
```

El XML debe conservar su estructura y las demás entradas, sin `pms_sellmode`. El ajuste debe devolver `0`.

### 4. Reiniciar y restablecer desde Ajustes

```sh
reboot
```

Tras arrancar, abrir:

**Ajustes → Sistema y actualizaciones → Hacer copia de seguridad y restablecer → Restablecer teléfono → Borrar todos los datos.**

En la unidad probada, el bloqueo había desaparecido. Se confirmó el borrado y se esperó hasta la selección de idioma y la configuración inicial.

## Resultado comprobado

El propietario confirmó que la demostración ya no se iniciaba al apagarse la pantalla. Tras completar la configuración y autorizar de nuevo ADB:

| Consulta | Resultado |
| --- | --- |
| `settings get secure oplus.software.pms_sellmode` | `null` |
| `settings get global device_demo_mode` | `null` |
| `settings get secure user_setup_complete` | `1` |
| `getprop sys.boot_completed` | `1` |

Shark y KernelSU ya no estaban instalados tras el borrado.

## Qué no funcionó en este caso

- Renombrar solamente `sale_mode.fea`.
- Cerrar y volver a abrir Ajustes.
- Enviar el broadcast de restablecimiento a `MasterClearReceiver`: no produjo un borrado observable.
- Entrar en el recovery: solo ofrecía «Reboot device».

## Restauración de los cambios antes de borrar

Si se necesita revertir y se conserva root, restaurar el XML respaldado y el valor seguro original. Si se utilizaron exactamente los nombres de esta guía y el ajuste original era `1`:

```sh
cp -p /data/system/oplus_persist_features.xml.backup /data/system/oplus_persist_features.xml
restorecon /data/system/oplus_persist_features.xml
settings put secure oplus.software.pms_sellmode 1
mv /data/format_unclear/screensavers/sale_mode.fea.backup /data/format_unclear/screensavers/sale_mode.fea
sync
```

Comprobar los archivos antes de restaurar para evitar sobrescribir cambios posteriores. Estos comandos no recuperan datos borrados por un restablecimiento.

## Límites y aportaciones

El procedimiento completo seguido de restablecimiento funcionó en esta unidad. No se aisló si bastaba con modificar solo el XML o solo el ajuste seguro. No se comprobó la persistencia tras futuras actualizaciones. Tampoco se demostró que un restablecimiento sin estos cambios previos quitara el modo tienda.

Para aportar otro resultado, indicar modelo exacto, versión de firmware, valores originales, pasos realizados y comportamiento tras reiniciar y restablecer. No publicar números de serie, IMEI, cuentas ni registros sin revisar.
