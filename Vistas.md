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
1. Para mostrar los datos que tenemos en una tabla en una vista, debemos enviar la información desde el controlador.

2. A continuación un ejemplo de la forma en la que enviamos todos los datos de la tabla Contactos a una vista.
```csharp
[HttpGet]
public async Task<IActionResult> Index()
{
	// Here I send all the contact table data
	return View(await _context.Contacts.ToListAsync());
}
```

3. En el archivo de la vista que lleva el mismo nombre que nuestro método (en este caso Index), debemos indicar que recibiremos el modelo enviado.
```csharp
// Here I receive the data sent by the index method
@model IEnumerable<Contact>
@{
    ViewData["Title"] = "Home Page";
}
```
Imagen referencial de origen de los nombres
![image](https://github.com/PozoCode/BaseMVC7/assets/35204280/c667a7e1-aba3-44db-b99d-02b86b9da77e)

4. Mostrar el nombre de la columna
con el siguiente código, mostraremos el nombre del campo o columna de la tabla Contac.
```csharp
<th>@Html.DisplayNameFor(m => m.ContactId)</th>
```

5. Mostrar valores de un campo o columna
con el siguiente código accedemos al valor que tiene el campo ContactId de la tabla Contac
```csharp
<td>@Html.DisplayFor(m => contact.ContactId)</td>
```


6. Ejemplo de visualización de datos en una tabla
```csharp
<table class="table table-bordered" id="tablaUsuarios" width="100%" cellspacing="0">
	<thead>
		<tr>
			<th>@Html.DisplayNameFor(m => m.ContactId)</th>
			<th>@Html.DisplayNameFor(m => m.Name)</th>
			</tr>
	</thead>
	<tbody>
		@foreach (var contact in Model)
		{
			<tr>
				<td>@Html.DisplayFor(m => contact.ContactId)</td>
				<td>@Html.DisplayFor(m => contact.Name)</td>
			</tr>
		}
	</tbody>
</table>
```
El resultado obtenido sería

![image](https://github.com/PozoCode/BaseMVC7/assets/35204280/36d5084a-d6f7-4323-ae05-389c124068c5)

