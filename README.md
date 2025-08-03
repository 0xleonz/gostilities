# gostilities

`gostilities` es un conjunto de herramientas CLI escritas en Go para facilitar tareas comunes de desarrollo, automatización y configuración. Cada herramienta es independiente, modular y enfocada en resolver un problema específico.

## 🧰 Herramientas incluidas

| Comando    | Descripción breve                                   |
|------------|-----------------------------------------------------|
| `gitz`     | Wrapper inteligente para Git con comandos como `add`, `commit`, `push` y más |
| `gocv`     | Compilador de currículums en Typst con configuraciones YAML |
| `bootstrap`| Automatiza la post-instalación de sistemas Linux usando YAML |
| `tybook`   | Gestión de libros o cursos escritos en Typst        |

> Todas las herramientas usan `cobra`, y la mayoría usan YAML como formato de configuración.

---

## 🔧 Instalación

Asegúrate de tener Go instalado (v1.20+ recomendado). Luego puedes instalar las herramientas así:

```bash
go install gitlab.com/0xleonz/gostilities/cmd/gitz@latest
go install gitlab.com/0xleonz/gostilities/cmd/gocv@latest
go install gitlab.com/0xleonz/gostilities/cmd/bootstrap@latest
go install gitlab.com/0xleonz/gostilities/cmd/tybook@latest
