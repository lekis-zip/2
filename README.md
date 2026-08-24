print("\tOLETIN DE CALIFICACIONES")
print("__________________________")
suma_notas=0
cantidad_cursos=0
nota_max=-1
nota_min=21
curso_mayor=""
curso_menor=""
continuar="s"
reporte_notas=""
while continuar.lower()=="s":
    print("curso Nro",(cantidad_cursos+1));
    curso=input("ingresar curso: ")
    nota=float(input("Ingresar nota[0-20]: "))
    if nota <0 or nota >20 or curso=="":
        print("error: la nota es entre 0 y 20 y el curso no puede estar vacio")
    else:
        suma_notas+=nota
        cantidad_cursos+=1
        reporte_notas+=f"{curso}:{nota}\n"
        if nota>nota_max:
            nota_max=nota
            curso_mayor=curso
        if nota<nota_min:
            nota_min=nota
            curso_menor=curso
        print("REGISTRO EXITOSO.....")
    continuar=input("Desea continuar(s/n): ")
print("*****************************")
print("\tREPORTE DE NOTAS")
print("*****************************")
promedio=suma_notas/cantidad_cursos
print("Cursos:\n",reporte_notas)
print("Cursos evaluados: ",cantidad_cursos)
print("Promedio: ",promedio)
print("La nota maxima: ",curso_mayor," ",nota_max)
print("La nota minima: ",curso_menor," ",nota_min)
if promedio>=13:
    print("Condicion academica: APROBADO")
elif promedio>=10.5:
    print("Condicion academica: RECUPERACION")
else:
    print("Condicion academica: DESAPROBADO")