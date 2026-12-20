# SwiftUIVideoExporter

Render a SwiftUI view at each frame of a video and save it as an MP4, MOV, or M4V file.

## Installation

Use Swift 6.1 or later and target iOS 17 or macOS 14 or later. In Xcode, add
[SwiftUIVideoExporter](https://github.com/lynns-lab/SwiftUIVideoExporter)
as a Swift package dependency and link the `SwiftUIVideoExporter` product.

## Export a video

The frame closure receives the elapsed time in seconds. Use it to draw each
frame. This example renders a five-second countdown at 30 frames per second.

```swift
import AVFoundation
import SwiftUI
import SwiftUIVideoExporter

func exportCountdown() async throws -> URL {
    try await SwiftUIVideoExporter.export(
        duration: 5,
        fps: 30,
        renderSize: CGSize(width: 1920, height: 1080),
        displayScale: 1,
        progress: { print($0) }
    ) { time in
        Text(String(5 - Int(time)))
            .font(.system(size: 240))
            .foregroundStyle(.white)
            .frame(width: 1920, height: 1080)
            .background(.black)
    }
}
```

The progress callback receives values from 0 to 1 on the main actor.
The returned URL points to a temporary file. Move or copy it if you want
to keep the video. To change the default MP4 format, pass `fileType: .mov`
or `fileType: .m4v` before `displayScale`.

## Apps Using

<p float="left">
    <a href="https://apps.apple.com/jp/app/tweetpd/id1671411031"><img src="https://i.imgur.com/AC6eGdx.png" width="65" height="65"></a>
</p>

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.
