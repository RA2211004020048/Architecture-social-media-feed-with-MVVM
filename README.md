# Architecture-social-media-feed-with-MVVM
import Foundation import Combine  enum FeedItemType: String, Codable {     case text, image, videoPreview     case custom(String) }  struct FeedItem: Identifiable, Codable {     let id: UUID     let type: FeedItemType     let author: String     let contentText: String?     let imageURL: URL?     let videoPreviewURL: URL?     let timestamp: Date }
