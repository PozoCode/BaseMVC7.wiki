## Añadir modelo
Por lo general añadimos los modelos en la carpeta Models del proyecto.

![image](https://github.com/PozoCode/BaseMVC7/assets/35204280/f999b208-e3f8-46c8-8d60-f12fb74eaed6)

Este modelo tiene los campos que tiene nuestra tabla, por ejemplo.

```csharp
public class Contact
    {
        [Key]
        public int ContactId { get; set; }

        [Required(ErrorMessage = "El nombre es obligatorio")]
        public string Name { get; set; }

        [Required(ErrorMessage = "El apellido paterno es obligatorio")]
        public string LastName { get; set; }

        [Required(ErrorMessage = "El apellido materno es obligatorio")]
        public string MotherLastName { get; set; }

        [Required(ErrorMessage = "El número de celular es obligatorio")]
        public string MobilePhone { get; set; }

        [Required(ErrorMessage = "La fecha de nacimiento es obligatorio")]
        public DateTime BirthDate { get; set; }

        [Required(ErrorMessage = "El campo Email es obligatorio")]
        [EmailAddress(ErrorMessage = "El correo no es valido")]
        public string Email { get; set; }

        public DateTime CreateDate { get; set; }
    }
```

## Añadir modelos al dataset
Cada vez que realicemos una migración, es necesario que el modelo que queremos migrar esté agregado al archivo "ApplicationDbContext" cómo un dataset.
Si no agregamos el modelo, este no podrá ser creado en nuestra tabla.

```csharp
public class ApplicationDbContext : DbContext
{

	public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options)
	{
			
	}

	// Here are all the models

	DbSet<Contact> Contacts { get; set; }

}
```

## Añadir migración
Primero debemos crear los archivos de la migración, esto se logra con el siguiente comando ejecutado desde la terminal.

```
add-migration "Texto que identifique la migracion"
```

## Actualizar la base de datos
con este código actualizamos la base de datos, con esto podremos visualizar nuestra tabla o base de datos.

```
update-dabase
```

Si revisamos nuestra base de datos, deberíamos visualizar una nueva tabla con el mismo nombre de nuestro modelo.
