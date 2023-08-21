## Establecer página por defecto
Esta configuración la encontraremos en el archivo "Program.cs" del proyecto.

![image](https://github.com/PozoCode/BaseMVC7/assets/35204280/1871b4dc-af2e-45cf-b3f7-a7607e87ef58)

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```
* Home => Nombre del controlador

![image](https://github.com/PozoCode/BaseMVC7/assets/35204280/03fae90f-0ba4-4a01-a8c0-71d69a78fa9f)

* Index => método y página
```csharp
// This method is in the Home Controller
public IActionResult Index()
{
	return View();
}
```
* id => opcional

## Archivos de las vistas
Cada método está relacionado a un archivo cshtml, por ejemplo, en el caso de Index.
Views => Home => Index.cshtml

![image](https://github.com/PozoCode/BaseMVC7/assets/35204280/d0042d1c-db43-4d8b-852b-654fb77beeee)

## Mostrar datos en una vista