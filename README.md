# ExamenETpeliculas = {
    'P101': ['Luz de Otoño', 'drama', 110, 'B', 'Español', False],
    'P102': ['Noche Neón', 'acción', 125, 'C', 'Ingles', True],
    'P103': ['Planeta Agua', 'documental', 90, 'A', 'Español', False],
    'P104': ['Risa Total', 'comedia', 105, 'A', 'Español', True],
    'P105': ['Código Zero', 'thriller', 118, 'C', 'Ingles', True],
    'P106': ['Viaje Lunar', 'ciencia ficción', 132, 'B', 'Ingles', False],
    }

cartelera = {
    'P101': [5990, 40],
    'P102': [7990, 0],
    'P103': [4990, 25],
    'P104': [6990, 12],
    'P105': [8990, 8],
    'P106': [7490, 3],
    }

def leer_opcion():
    print("========== MENÚ PRINCIPAL ==========")
    print("1. Cupos por género")
    print("2. Búsqueda de películas por rango de precio")
    print("3. Actualizar precio de película")
    print("4. Agregar película")
    print("5. Eliminar película")
    print("6. Salir")
    print("=====================================")

    while True:
        try:
            opcion = int(input("Seleccione opción: "))
        
            if opcion>=1 and opcion<=6:
                return opcion
            else:
                print("Debe seleccionar una opción válida")
        except ValueError:
            print("Debe seleccionar una opción válida")

def cupos_genero(genero, diccionarioPeliculas, diccionarioCartelera):
    cantidadCupos = 0
    for codigoPeliculas, peliculas in diccionarioPeliculas.items():
        if genero == peliculas[1]:
            for codigoCartelera, cartelera in diccionarioCartelera.items():
                if codigoCartelera == codigoPeliculas:
                    cantidadCupos+=cartelera[1]
    print(f"La cantidad de películas de cupos disponibles de {genero} es {cantidadCupos}")

def busqueda_precio(p_min, p_max, diccionarioPeliculas, diccionarioCartelera):
    listaPrecioRango = []
    for codigoCartelera, cartelera in diccionarioCartelera.items():
        precio = cartelera[0]
        if precio>=p_min and precio<=p_max and cartelera[1]>0:
            for codigoPeliculas, peliculas in diccionarioPeliculas.items():
                if codigoPeliculas == codigoCartelera:
                    listaPrecioRango.append(f"{peliculas[0]}---{codigoPeliculas}")
    if len(listaPrecioRango)>0:
        listaPrecioRango.sort()
        for peliculas in listaPrecioRango:
            print(peliculas)
    else:
        print("No hay películas en ese rango de precios.")

def buscar_pelicula(codigo, diccionarioCartelera):
    for codigoCartelera in diccionarioCartelera.keys():
        if codigo == codigoCartelera:
            return True
        
    return False


def actualizar_precio(codigo, nuevo_precio, diccionarioCartelera):
    if buscar_pelicula(codigo, diccionarioCartelera) == True:
        precioPelicula = diccionarioCartelera[0]
        precioPelicula = nuevo_precio
        return True
    else:
        return False
def validaCodigo(codigo):
    if codigo.strip() == "":
        return False
    else:
        return True

def validaCodigoExistente(codigo, diccionarioCartelera):
    if buscar_pelicula(codigo, diccionarioCartelera)==True:
        return False
    else:
        return True

def validaTitulo(titulo):
    if titulo.strip() == "":
        return False
    else:
        return True

def validaGenero(genero):
    if genero.strip() == "":
        return False
    else:
        return True
def validaDuracion(duracion):
    try:
        duracion = int(duracion)
        if duracion>0:
            return True
        else:
            return False
    except ValueError:
        return False
def validaClasificacion(clasificacion):
    
    return clasificacion == "A", "B", "C"

def validaIdioma(idioma):
    if idioma.strip() == "":
        return False
    else:
        return True
def valida3d(es_3d):
    if es_3d=="s":
        return True
    else:
        return False
def validaPrecio(precio):
    try:
        precio = int(precio)
        if precio>0:
            return True
        else:
            return False
    except ValueError:
        return False

def validaCupos(cupos):
    try:
        cupos = int(cupos)
        if cupos>=0:
            return True
        else:
            return False
    except ValueError:
        return False
def agregar_pelicula(codigo, titulo, genero, duracion, clasificacion, idioma, es_3d, precio, cupos, peliculas, cartelera):
    peliculas = {peliculas[codigo, titulo, genero, duracion, clasificacion, idioma, es_3d]}
    cartelera = {cartelera[codigo, precio, cupos]}
    
def eliminar_pelicula(codigo, diccionarioPeliculas, diccionarioCartelera):
    if buscar_pelicula(codigo, diccionarioCartelera)==True:
        del diccionarioPeliculas[codigo]
        del diccionarioCartelera[codigo]
        return True
    else:
        return False

while True:
    opcionSeleccionada = leer_opcion()

    match opcionSeleccionada:
        case 1:
            genero = input("Ingrese el género que desea buscar: ").strip().lower()

            cupos_genero(genero, peliculas, cartelera)
        case 2:
            while True:
                try:
                    precioMin = int(input("Ingrese el precio mínimo: "))
                    precioMax = int(input("Ingrese el precio máximo: "))
                    if precioMin<0 and precioMin>precioMax:
                        print("El precio mínimo debe ser mayor a cero y no debe ser mayor que el precio Máximo")
                    elif precioMin<0 or precioMin>precioMax:
                        print("El precio mínimo debe ser mayor a cero y no debe ser mayor que el precio Máximo")
                    else:
                        busqueda_precio(precioMin, precioMax, peliculas, cartelera)
                        break
                except ValueError:
                    print("Debe ingresar valores enteros")
        case 3:
            while True:
                codigoPelicula = input("Ingrese el código de la película que desea actualizar: ").strip().upper()
                while True:
                    try:
                        precioNuevo = int(input("Ingrese el nuevo precio: "))
                        if precioNuevo<=0:
                            print("Debe ingresar valores enteros positivos")
                        else:
                            break
                    except ValueError:
                        print("Debe ingresar valores enteros")
                actualizado = actualizar_precio(codigoPelicula, precioNuevo, peliculas, cartelera)
                if actualizado == True:
                    print("Precio actualizado")
                else:
                    print("El código no existe")
                otroPrecio = input("¿Desea actualizar otro precio (s/n)?: ").strip().lower()
                if otroPrecio=="s":
                    continue
                else:
                    break
        case 4:
            codigo = input("Ingrese código de la película que desea agregar: ")
            titulo = input("Ingrese el título de la película que desea agregar: ").title()
            genero = input("Ingrese el género de la película que desea agregar: ").lower()
            clasificacion = input("Ingrese la clasificación de la película que desea agregar (A/B/C): ").upper()
            idioma = input("Ingrese el idioma de la película que desea agregar: ").title()
            es_3d = input("Ingrese si la película que desea agregar es en 3D (s/n): ").lower()
            while True:
                try:
                    duracion = int(input("Ingrese la duración de la película que desea agregar: "))
                    precio = int(input("Ingrese el precio de la película que desea agregar: "))
                    cupos = int(input("Ingrese la cantidad de cupos disponibles de la película que desea agregar: "))
                    if duracion == int(duracion) or precio == int(precio) or cupos == int(cupos):
                        break
                    elif duracion == int(duracion) and precio == int(precio) and cupos == int(cupos):
                        break
                    else:
                        print("Debe ingresar valores enteros positivos")

                except ValueError:
                    print("Debe ingresar valores enteros positivos")

            if not validaCodigo(codigo) and not validaCodigoExistente:
                print("Debe ingresar un código válido y que no esté registrado anteriormente")
            elif not validaTitulo(titulo):
                print("Debe ingresar un título válido")
            elif not validaGenero(genero):
                print("Debe ingresar un género válido")
            elif not validaDuracion(duracion):
                print("Debe ingresar una duración válida")
            elif not validaClasificacion(clasificacion):
                print("Debe ingresar una clasificación válida")
            elif not validaIdioma(idioma):
                print("Debe ingresar un idioma válido")
            elif not valida3d(es_3d):
                print("Debe ingresar un valor válido")
            elif not validaPrecio(precio):
                print("Debe ingresar un valor entero positivo")
            elif not validaCupos(cupos):
                print("Debe ingresar un valor entero mayor o igual a cero")
            else:
                if validaCodigo(codigo) and validaTitulo(titulo) and validaGenero(genero) and validaDuracion(duracion) and validaClasificacion(clasificacion) and validaIdioma(idioma) and valida3d(es_3d) and validaPrecio(precio) and validaCupos(cupos):
                    agregar_pelicula(codigo, titulo, genero, duracion, clasificacion, idioma, es_3d, precio, cupos, peliculas, cartelera)                
                    print("Película agregada")
                else:
                    print("El código ya existe")
        case 5:
            codigoEliminar = input("Ingrese el código de la película que desea eliminar: ").strip().upper()
            peliculaEliminada = eliminar_pelicula(codigoEliminar, peliculas, cartelera)
            if peliculaEliminada==True:
                print("Película eliminada")
            else:
                print("El código no existe")
        case 6:
            print("Programa finalizado.")
            break
