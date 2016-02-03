This class publicly inherits from [sf::Sprite](http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Sprite.php)

## Constructors
    AnimatedSprite()
    AnimatedSprite(sf::Time)
    AnimatedSprite(sf::Time, const sf::Texture &)

## Deconstructor
    ~AnimatedSprite()

## Public Member Functions
    std::vector<sf::IntRect>::size_type getNumOfFrames() const
    const sf::Transformable *getFrameBound(uint32_t) const
    const sf::IntRect *getFrameRect(uint32_t) const
    sf::Time getFrameDelay() const
    void setFrameDelay(sf::Time)
    uint32_t getFrameIndex() const
    sf::Time getTimePast() const
    bool getIsPlaying() const
    std::vector<sf::IntRect *>::size_type addFrame(sf::IntRect &, sf::Transformable &)
    std::pair<sf::IntRect *, sf::Transformable *> removeFrame(uint32_t)
    void start()
    void stop()
    void restart()
    void update(sf::Time)
    void setOrigin(float, float)
    void setOrigin(const sf::Vector2f &)
    void setPosition(float, float)
    void setPosition(const sf::Vector2f &)
    void move(float, float)
    void move(const sf::Vector2f &)
    void setRotation(float)
    void rotate(float angle)
    void setScale(float, float)
    void setScale(const sf::Vector2f &)
    void scale(float, float)
    void scale(const sf::Vector2f &)

## Constructor Documentation

#### `AnimatedSprite()`
Basic constructor that sets all members to 0. Frame delay is set to zero so it is recommended to use setFrameDelay() after sprite is constructed.

#### `AnimatedSprite(sf::Time fd)`
Same as basic constructor only this one sets the frame delay as the passed in sf::Time.

#### `AnimatedSprite(sf::Time fd, const sf::Texture &t)`
Uses the super constructor with the sf::Texture t and sets the frame delay with the sf::Time fd.

## Deconstructor Documentation

#### `~AnimatedSprite()`
Basic deconstructor

## Member Function Documentation

#### `std::vector<sf::IntRect>::size_type getNumOfFrames() const`
Returns the number frames in the animation. If there are no frames then this function will return 0. std::vector<sf::IntRect>::size_type can be used and treated like an int.

#### `const sf::Transformable *getFrameBound(uint32_t idx) const`
Returns the transformable that defines the bounds of the frame at index idx.

#### `const sf::IntRect *getFrameRect(uint32_t idx) const`
Returns the rectangle that defines the bounds of the sprite being drawn.

#### `sf::Time getFrameDelay() const`
Returns the amount of time between frames.

#### `void setFrameDelay(sf::Time fd)`
Sets the amount the time between frames.

#### `uint32_t getFrameIndex() const`
Gets the index of the frame that the animation is on.

#### `sf::Time getTimePast() const`
Gets the amount time that has past since the last frame transition.

#### `bool getIsPlaying() const`
Returns true if the animation is playing, false otherwise

#### `std::vector<sf::IntRect *>::size_type addFrame(sf::IntRect &newRect, sf::Transformable &newTrans)`
Adds a new frame to the animation. Frames require a rectangle for the sprite and a sf::Transformable that gives that frame its bounds. The added sf::Transformables will have there transformation set to the same transformation of the calling object. If the passed in sf::Transformable is an sg::Entity or an sg::AnimatedSprite then this function will throw a std::invalid_argument exception.

#### `std::pair<sf::IntRect *, sf::Transformable *> removeFrame(uint32_t idx)`
Removes the frame at idx and returns a std::pair of the sf::IntRect and sf::Transformable that made up that frame.

#### `void start()`
Start the animation.

#### `void stop()`
Stop the animation.

#### `void restart()`
Start the animation over from the beginning.

#### `void update(sf::Time tslu)`
Update the animation by passing in time since last update (tslu).

#### `void setOrigin(float x, float y)`
Sets the origin of all frames of the animation to be the passed in x, and y.

#### `void setOrigin(const sf::Vector2f &origin)`
Sets the origin of all frames of the animation to be the passed in origin parameter.

#### `void setPosition(float x, float y)`
Sets the position of all frames of the animation to be the passed in x, and y.

#### `void setPosition(const sf::Vector2f &position)`
Sets the position of all frames of the animation to be the passed in position.

#### `void move(float offsetX, float offsetY)`
Moves the position of all frames of the animation by the passed in offsetX, and offsetY.

#### `void move(const sf::Vector2f &offset)`
Moves the position of all frames of the animation by the passed in offset.

#### `void setRotation(float angle)`
Sets the rotation of all frames of the animation to be the passed in angle.

#### `void rotate(float angle)`
Rotates all frames of the animation to by the passed in angle.

#### `void setScale(float factorX, float factorY)`
Sets the scale of all frames of the animation to be the passed in factorX, and factorY.

#### `void setScale(const sf::Vector2f & factor)`
Sets the scale of all frames of the animation to be the passed in factor.

#### `void scale(float factorX, float factorY)`
Scales of all frames of the animation by the passed in factorX, and factorY.

#### `void scale(const sf::Vector2f &factor)`
Scales of all frames of the animation by the passed in factor.