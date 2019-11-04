Liste des différentes améliorations apportées au code de l'application : 

- [Correction des bugs](#correction-des-bugs)
  - [`controller.js - addItem()` - Faute de frappe](#controllerjs---additem---faute-de-frappe)
  - [`store.js - save()` - Création des ID](#storejs---save---cr%c3%a9ation-des-id)
- [Simplification du code](#simplification-du-code)
  - [Suppression code inutile](#suppression-code-inutile)
    - [Une boucle inutile](#une-boucle-inutile)
      - [`controller.js - removeItem()` #157](#controllerjs---removeitem-157)
    - [Des conditions améliorées](#des-conditions-am%c3%a9lior%c3%a9es)
      - [`controller.js - addItem()` #86](#controllerjs---additem-86)
      - [`store.js - find()` #36](#storejs---find-36)
      - [`view.js - _elementComplete()` #60](#viewjs---elementcomplete-60)
      - [`view.js - _editItem()` #80](#viewjs---edititem-80)
      - [`view.js - _editItemDone()` #101](#viewjs---edititemdone-101)
  - [Refactorisation de la méthode `bind()`](#refactorisation-de-la-m%c3%a9thode-bind)
    - [`view.js - bind()` #214](#viewjs---bind-214)
- [Passage du projet sous Webpack 4](#passage-du-projet-sous-webpack-4)

## Correction des bugs

### `controller.js - addItem()` - Faute de frappe

Le premier bug corrigé correspondait à une faute de frappe sur le nom de la méthode `addItem()` (`adddItem()`). Ce bug empêchait tout simplement la création de nouvelles tâches.

````javascript
Controller.prototype.addItem = function (title) { // avant : adddItem
	var self = this;

	if (title.trim() === '') {
		return;
	}

	self.model.create(title, function () {
		self.view.render('clearNewTodo');
		self._filter(true);
	});
};
````

### `store.js - save()` - Création des ID

La création des ID n'est pas un bug mais pourrait le devenir car la façon de créer l'identifiant ne le rend pas unique. Et si deux identifiants étaient amenés à être identique, il y aurait un bug.

Pour corriger celà, il est possible d'utiliser une méthode basée sur la génération de date. On utilisera ici la méthode `Date.now()` qui renvoie le nombre de millisecondes écoulées depuis le 1er Janvier 1970. Cet identifiant est donc unique !

Voici la méthode save, améliorée :

````javascript
save(updateData, callback, id) {
    var data = JSON.parse(localStorage[this._dbName]);
    var todos = data.todos;
    callback = callback || function() {};

    // Si un ID a été renseigné, trouver l'item et mettre à jour chaque propriété
    if (id) {
        for (var i = 0; i < todos.length; i++) {
            if (todos[i].id === id) {
                for (var key in updateData) {
                    todos[i][key] = updateData[key];
                }
                break;
            }
        }
        localStorage[this._dbName] = JSON.stringify(data);
        callback.call(this, todos);
    } else {
        // Assigner un ID
        updateData.id = Date.now();
        todos.push(updateData);
        localStorage[this._dbName] = JSON.stringify(data);
        callback.call(this, [updateData]);
    }
}
````

## Simplification du code

### Suppression code inutile
 
Nous avons ici fait des améliorations au niveau de la synthaxe du code. Dans tous les cas, le projet fonctionne mais nos changements améliorent la qualité du code.

#### Une boucle inutile

L'amélioration ici a été de supprimer la boucle `forEach` qui servait simplement à afficher un console.log de l'élément supprimé. 

Au lieu de ça, nous avons ajouté ce console.log directement dans la méthode remove du modèle. Grâce à cette amélioration, nous économisons une boucle et un traitement inutile.

##### `controller.js - removeItem()` #157

Code initial :

````javascript
Controller.prototype.removeItem = function (id) {
    var self = this;
    var items;
    self.model.read(function(data) {
        items = data;
    });

    items.forEach(function(item) {
        if (item.id === id) {
            console.log("Element with ID: " + id + " has been removed.");
        }
    });

    self.model.remove(id, function () {
        self.view.render('removeItem', id);
    });

    self._filter();
};
````

Code amélioré :

````javascript
removeItem(id) {
    var self = this;
    var items;
    self.model.read(function(data) {
        items = data;
    });

    self.model.remove(id, function() {
        self.view.render('removeItem', id);
        console.log('Element with ID: ' + id + ' has been removed.');
    });
    self._filter();
}
````

#### Des conditions améliorées

Les 5 cas suivant présentent une amélioration de la syntaxe du code. Au lieu d'utiliser une condition pour effectuer un simple `return`, nous allons utiliser une condition dans tous le code. C'est une manière plus logique de faire.

##### `controller.js - addItem()` #86

Code initial :

````javascript
Controller.prototype.adddItem = function (title) {
    var self = this;

    if (title.trim() === '') {
        return;
    }

    self.model.create(title, function () {
        self.view.render('clearNewTodo');
        self._filter(true);
    });
};
````

Code amélioré :

````javascript
addItem(title) {
    var self = this;

    if (title.trim() !== '') {
        self.model.create(title, function() {
            self.view.render('clearNewTodo');
            self._filter(true);
        });
    }
}
````

##### `store.js - find()` #36

Code initial :

````javascript
Store.prototype.find = function (query, callback) {
    if (!callback) {
        return;
    }

    var todos = JSON.parse(localStorage[this._dbName]).todos;

    callback.call(this, todos.filter(function (todo) {
        for (var q in query) {
            if (query[q] !== todo[q]) {
                return false;
            }
        }
        return true;
    }));
};
````

Code amélioré :

````javascript
find(query, callback) {
    if (callback) {
        var todos = JSON.parse(localStorage[this._dbName]).todos;
        callback.call(
            this,
            todos.filter(function(todo) {
                for (var q in query) {
                    if (query[q] !== todo[q]) {
                        return false;
                    }
                }
                return true;
            })
        );
    }
}
````

##### `view.js - _elementComplete()` #60

Code initial :

````javascript
View.prototype._elementComplete = function (id, completed) {
    var listItem = qs('[data-id="' + id + '"]');

    if (!listItem) {
        return;
    }

    listItem.className = completed ? 'completed' : '';

    // In case it was toggled from an event and not by clicking the checkbox
    qs('input', listItem).checked = completed;
};
````

Code amélioré :

````javascript
_elementComplete(id, completed) {
    var listItem = qs('[data-id="' + id + '"]');

    if (listItem) {
        listItem.className = completed ? 'completed' : '';
        // On définit la tâche comme terminée par défaut
        qs('input', listItem).checked = completed;
    }
}
````

##### `view.js - _editItem()` #80

Code initial :

````javascript
View.prototype._editItem = function (id, title) {
    var listItem = qs('[data-id="' + id + '"]');

    if (!listItem) {
        return;
    }

    listItem.className = listItem.className + ' editing';

    var input = document.createElement('input');
    input.className = 'edit';

    listItem.appendChild(input);
    input.focus();
    input.value = title;
};
````

Code amélioré :

````javascript
_editItem(id, title) {
    var listItem = qs('[data-id="' + id + '"]');

    if (listItem) {
        listItem.className = listItem.className + ' editing';
        var input = document.createElement('input');
        input.className = 'edit';
        listItem.appendChild(input);
        input.focus();
        input.value = title;
    }
}
````

##### `view.js - _editItemDone()` #101

Code initial :

````javascript
View.prototype._editItemDone = function (id, title) {
    var listItem = qs('[data-id="' + id + '"]');

    if (!listItem) {
        return;
    }

    var input = qs('input.edit', listItem);
    listItem.removeChild(input);

    listItem.className = listItem.className.replace('editing', '');

    qsa('label', listItem).forEach(function (label) {
        label.textContent = title;
    });
};
````

Code amélioré :

````javascript
_editItemDone(id, title) {
    var listItem = qs('[data-id="' + id + '"]');

    if (listItem) {
        var input = qs('input.edit', listItem);
        listItem.removeChild(input);
        listItem.className = listItem.className.replace('editing', '');
        qsa('label', listItem).forEach(function(label) {
            label.textContent = title;
        });
    }
}
````


### Refactorisation de la méthode `bind()`

Nous avons remplacé les conditions `if else if` par un traitement `switch`. Ce choix à plusieurs avantages :

- Lisibilité du code
- Maintenabilité du code
- Performance du traitement

A plus grande échelle, ce choix améliorerait surement les performances d'un projet.

#### `view.js - bind()` #214

Code initial :

````javascript
View.prototype.bind = function (event, handler) {
    var self = this;
    if (event === 'newTodo') {
        $on(self.$newTodo, 'change', function () {
            handler(self.$newTodo.value);
        });

    } else if (event === 'removeCompleted') {
        $on(self.$clearCompleted, 'click', function () {
            handler();
        });

    } else if (event === 'toggleAll') {
        $on(self.$toggleAll, 'click', function () {
            handler({completed: this.checked});
        });

    } else if (event === 'itemEdit') {
        $delegate(self.$todoList, 'li label', 'dblclick', function () {
            handler({id: self._itemId(this)});
        });

    } else if (event === 'itemRemove') {
        $delegate(self.$todoList, '.destroy', 'click', function () {
            handler({id: self._itemId(this)});
        });

    } else if (event === 'itemToggle') {
        $delegate(self.$todoList, '.toggle', 'click', function () {
            handler({
                id: self._itemId(this),
                completed: this.checked
            });
        });

    } else if (event === 'itemEditDone') {
        self._bindItemEditDone(handler);

    } else if (event === 'itemEditCancel') {
        self._bindItemEditCancel(handler);
    }
};
````

Code amélioré :

````javascript
bind(event, handler) {
    var self = this;
    // amélioration
    switch (event) {
        case 'newTodo':
            $on(self.$newTodo, 'change', function() {
                handler(self.$newTodo.value);
            });
            break;
        case 'removeCompleted':
            $on(self.$clearCompleted, 'click', function() {
                handler();
            });
            break;
        case 'toggleAll':
            $on(self.$toggleAll, 'click', function() {
                handler({ completed: this.checked });
            });
            break;
        case 'itemEdit':
            $delegate(self.$todoList, 'li label', 'dblclick', function() {
                handler({ id: self._itemId(this) });
            });
            break;
        case 'itemRemove':
            $delegate(self.$todoList, '.destroy', 'click', function() {
                handler({ id: self._itemId(this) });
            });
            break;
        case 'itemToggle':
            $delegate(self.$todoList, '.toggle', 'click', function() {
                handler({
                    id: self._itemId(this),
                    completed: this.checked,
                });
            });
            break;
        case 'itemEditDone':
            self._bindItemEditDone(handler);
            break;
        case 'itemEditCancel':
            self._bindItemEditCancel(handler);
            break;
    }
}
````

## Passage du projet sous Webpack 4

Pour les besoins de notre audit de performance, nous avons testé une configuration du projet sous Webpack 4. Il s'avère que le projet est beaucoup plus performant et maintenable sous Webpack. Il s'agit donc d'une amélioration que vous pouvez consulter ici :

- Le [code du projet](https://github.com/thomas-claireau/P8-Openclassrooms/tree/webpack) sous webpack
- Le [projet en ligne](http://app.thomas-claireau.fr/openclassrooms/todolistapp/webpack/) sous webpack

