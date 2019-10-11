Liste des différentes améliorations apportées au code de l'application : 

- [Création de classes -> norme ES6]()
- [Simplification du code]()
  - [Suppression code inutile]()
  - [Refactorisation de la méthode `bind()`]()
- [Passage du projet sous Webpack 4]()

## Création de classes -> norme ES6

## Simplification du code

### Suppression code inutile

#### `controller.js - removeItem()` #157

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

##### Explications :

#### `controller.js - addItem()` #86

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

##### Explications :

#### `store.js - find()` #36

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

##### Explications :

#### `view.js - _elementComplete()` #60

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

##### Explications :

#### `view.js - _editItem()` #80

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

##### Explications :

#### `view.js - _editItemDone()` #101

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

##### Explications :


## Refactorisation de la méthode `bind()`

### `view.js - bind()` #214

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

#### Explications :

## Passage du projet sous Webpack 4

