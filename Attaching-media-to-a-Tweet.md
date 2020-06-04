To attach media (images / GIFs / videos) to a Tweet, we first have to upload the media independently and then include the returned `mediaId` in the `statuses/update` request (`twitterApi.tweetService.update(status: '...')`).

## Keep in mind
* This package supports the chunked media upload.
* A chunk is <= 5 MB in size
* A tweet may contain up to 4 images, 1 animated GIF or 1 video.
* Images must be <= 5 MB; GIFs <= 15 MB; videos <= 512 MB

More specifications and recommendations are listed [here](https://developer.twitter.com/en/docs/media/upload-media/uploading-media/media-best-practices).

---

## Chunked media upload
* The upload is initialized using `twitterApi.mediaService.uploadInit(...)`
* Each chunk of the media is uploaded using `twitterApi.mediaService.uploadAppend(...)`
* After the full media is uploaded, `twitterApi.mediaService.uploadFinalize(...)` needs to be called.
* After finalizing the upload, it may be necessary to wait for Twitter to process the upload to proceed with the Tweet creation. `twitterApi.mediaService.uploadStatus(...)` can be used to periodically poll for updates of the media processing operation until a succeeded status is returned and the media can be attached to the Tweet.

// Todo: Add full example