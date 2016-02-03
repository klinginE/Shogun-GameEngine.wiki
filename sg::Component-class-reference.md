## Constructors
    Component()
    Component(sf::Drawable &, sf::Transformable &t)

## Public Member Variables
    sf::Drawable *d
    sf::Transformable *t

## Constructor Documentation

#### `Component()`
Basic Constructor sets d and t to NULL.

#### `Component(sf::Drawable &d, sf::Transformable &t)`
Sets d to the passed in d and sets t to the passed in t.

## Public Member Variable Documentation

#### `sf::Drawable *d`
Makes up the portion of the component that will be drawn to the screen.

#### `sf::Transformable *t`
Makes up the portion of the component that defines its shape.