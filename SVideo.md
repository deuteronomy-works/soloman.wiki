# SVideo

### import statement
```qml
import soloman 2.5
```

### Basic Usage
```qml

SVideo {
    id: vid
}

Button {
    text: "Play"
    onClicked: vid.play("path/to/soccer.mp4")
}
```

### Slots
```qml
play(filename)

```
```filename``` can either be a folder, a video, or an image. In the case of either a folder or an image, SVideo will attempt to play as stills.


### Properties
* currentFrame [str]
* aspectRation [bool]
* tile [int]
* tileEnumeration [READONLY | int]
