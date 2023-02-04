permisos


dar permisos a ltodas sucrusales y elegir contador

``` js
 if (!SSRolesPermisosValidate({ page: "BancoPage", permiso: "eliminar_movimiento" })) {
            if (!this.caja) {
                return <View />
            }
            if (this.caja.key != obj.key_caja) {
                return <View />
            }
        }

```
