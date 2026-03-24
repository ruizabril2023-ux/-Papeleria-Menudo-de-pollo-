# -Papeleria-Menudo-de-pollo-
Para que te genere un ticket de compra
use std::io::{self, Write};

#[derive(Clone)]
struct Producto {
    nombre: String,
    precio: f64,
}

fn main() {
    // 1. Definimos nuestras secciones (Inventario, Maquetas y Extras)
    let inventario = vec![
        Producto { nombre: "Libreta Profesional".to_string(), precio: 45.0 },
        Producto { nombre: "Paquete Hojas Blanca".to_string(), precio: 120.0 },
        Producto { nombre: "Caja de Colores (24)".to_string(), precio: 85.0 },
    ];

    let maquetas = vec![
        Producto { nombre: "Maqueta Sist. Solar".to_string(), precio: 350.0 },
        Producto { nombre: "Maqueta Célula".to_string(), precio: 280.0 },
    ];

    let trabajos_extras = vec![
        Producto { nombre: "Investigación (Hoja)".to_string(), precio: 15.0 },
        Producto { nombre: "Forrado de Libros".to_string(), precio: 25.0 },
        Producto { nombre: "Impresión Color".to_string(), precio: 10.0 },
    ];

    let mut carrito: Vec<Producto> = Vec::new();

    println!("--- BIENVENIDO A LA PAPELERÍA ---");

    loop {
        println!("\nELIJA UNA SECCIÓN:");
        println!("1. Inventario (Posesión)");
        println!("2. Maquetas");
        println!("3. Trabajos Extras");
        println!("4. GENERAR TICKET Y SALIR");
        print!("Selección: ");
        io::stdout().flush().unwrap();

        let mut opcion = String::new();
        io::stdin().read_line(&mut opcion).unwrap();
        let opcion: u32 = match opcion.trim().parse() {
            Ok(num) => num,
            Err(_) => continue,
        };

        match opcion {
            1 => mostrar_y_agregar(&inventario, &mut carrito),
            2 => mostrar_y_agregar(&maquetas, &mut carrito),
            3 => mostrar_y_agregar(&trabajos_extras, &mut carrito),
            4 => {
                imprimir_ticket(carrito);
                break; // Cerramos el programa
            }
            _ => println!("Opción no válida, intenta de nuevo."),
        }
    }
}

// Función para mostrar los productos de una sección y dejar que el usuario elija
fn mostrar_y_agregar(seccion: &Vec<Producto>, carrito: &mut Vec<Producto>) {
    println!("\n--- PRODUCTOS DISPONIBLES ---");
    for (i, p) in seccion.iter().enumerate() {
        println!("{}. {} - ${:.2}", i + 1, p.nombre, p.precio);
    }
    println!("0. Regresar al menú principal");
    print!("Seleccione el número del producto: ");
    io::stdout().flush().unwrap();

    let mut seleccion = String::new();
    io::stdin().read_line(&mut seleccion).unwrap();
    let index: usize = match seleccion.trim().parse() {
        Ok(num) => num,
        Err(_) => return,
    };

    if index > 0 && index <= seccion.len() {
        let producto_elegido = seccion[index - 1].clone();
        println!("(+) Agregado: {}", producto_elegido.nombre);
        carrito.push(producto_elegido);
    }
}

// Función final para imprimir el ticket
fn imprimir_ticket(carrito: Vec<Producto>) {
    if carrito.is_empty() {
        println!("\nNo se realizaron compras. ¡Hasta luego!");
        return;
    }

    let mut total = 0.0;
    println!("\n=================================");
    println!("       TICKET DE COMPRA          ");
    println!("=================================");
    println!("{:<22} {:>8}", "PRODUCTO", "PRECIO");
    println!("---------------------------------");

    for p in carrito {
        println!("{:<22} ${:>7.2}", p.nombre, p.precio);
        total += p.precio;
    }

    println!("---------------------------------");
    println!("{:<22} ${:>7.2}", "TOTAL A PAGAR:", total);
    println!("=================================");
    println!("  ¡Gracias por su compra!      ");
    println!("=================================\n");
}
