# Mtodos

> Une application de **notes** en Django : créer, lire, modifier et supprimer ses notes.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.1-092E20?logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![État](https://img.shields.io/badge/%C3%A9tat-termin%C3%A9-brightgreen)

Un projet d'apprentissage qui couvre le cycle complet d'un CRUD avec Django : modèle, vues, URL et templates.

---

## Fonctionnalités

- **Liste** des notes sur la page d'accueil.
- **Détail** d'une note en cliquant sur son titre (adresse lisible grâce au *slug* généré depuis le titre).
- **Ajout** d'une note (titre et description, date enregistrée automatiquement).
- **Modification** du titre et du contenu.
- **Suppression** avec page de confirmation.

## Modèle

```python
class NoteModel(models.Model):
    titre = models.CharField(max_length=100)
    slug = models.SlugField()            # rempli automatiquement avec slugify(titre)
    description = models.TextField()
    date = models.DateTimeField()
```

## Routes

| URL | Page |
|---|---|
| `/` | Liste des notes |
| `/add/` | Formulaire d'ajout |
| `/note_details/<slug>/` | Détail d'une note |
| `/update/<slug>/` | Formulaire de modification |
| `/delete_page/<id>` | Confirmation de suppression |
| `/admin/` | Administration Django |

## Démarrage

```bash
git clone https://github.com/M7-kode/Mtodos.git
cd Mtodos
python -m venv .venv
source .venv/bin/activate          # Windows : .venv\Scripts\activate
pip install django
cd src
python manage.py migrate
python manage.py runserver         # http://localhost:8000
```

## Structure

```
Mtodos/
├── src/
│   ├── manage.py
│   ├── Mtodo/              Configuration, templates HTML, CSS
│   └── todolist/           Modèle NoteModel et vues
└── .github/workflows/      Intégration continue Django
```

## Pistes d'amélioration

- [ ] Ajouter un `requirements.txt` à la racine : le workflow GitHub Actions l'attend pour installer Django, et lance `manage.py` depuis la racine alors qu'il est dans `src/`.
- [ ] Retirer `db.sqlite3` et les dossiers `__pycache__` du dépôt (les ajouter au `.gitignore`).
- [ ] Lire `SECRET_KEY` et `DEBUG` depuis des variables d'environnement.
- [ ] Utiliser `get_object_or_404` et un `ModelForm` pour valider les saisies d'ajout et de modification.

## Auteur

**Malick Aminou** · [@M7-kode](https://github.com/M7-kode)\
[LinkedIn](https://www.linkedin.com/in/malick-aminou-85a700343) · aminoumalickmich@gmail.com
