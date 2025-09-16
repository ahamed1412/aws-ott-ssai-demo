# AWS OTT SSAI (Server-Side Ad Insertion) Demo 🎬

This project demonstrates how OTT platforms can deliver adaptive bitrate streaming with **dynamic ad stitching** using AWS services.  

---

## 🏗️ Architecture

**Workflow:**
1. Upload content to **Amazon S3**
2. Use **AWS MediaConvert** to generate HLS output (`.m3u8` playlists + `.ts` segments)
3. Distribute securely via **Amazon CloudFront** (with OAC)
4. Configure **AWS MediaTailor** with:
   - HLS source path (not full `.m3u8` file)
   - VAST Ad Tag (Google sample used here)
5. Monitor ad requests & playback with **Amazon CloudWatch**
6. Play content on any HLS-compatible player  
---

## 🎯 Key Learnings
- **HLS Adaptive Bitrate Streaming** – how `.m3u8` and `.ts` segments are generated  
- **Secure Delivery with CloudFront OAC** – avoiding direct S3 exposure  
- **Server-Side Ad Insertion (SSAI)** – stitched ads resistant to ad blockers  
- **MediaTailor Configuration Gotchas** – importance of using folder path, not file path  
- **CloudWatch Monitoring** – tracking ad impressions, errors & playback events  

---

## 🔗 Demo Playback
👉 Try the ad-stitched playback here:  
`
https://a6e8bdaa49a34c0689ed9ed54a1c3ff9.mediatailor.ap-south-1.amazonaws.com/v1/master/bdfb8beb37e27cf392bf67d0656a819fe46c57c0/ssai-demo-config/index.m3u8

(Open in [HLS.js Demo Player](https://hlsjs.video-dev.org/demo/))  

---

## 📚 References
- [AWS MediaTailor Docs](https://docs.aws.amazon.com/mediatailor/)  
- [AWS MediaConvert Docs](https://docs.aws.amazon.com/mediaconvert/)  
- [AWS CloudFront Docs](https://docs.aws.amazon.com/cloudfront/)  
- [AWS CloudWatch Docs](https://docs.aws.amazon.com/cloudwatch/)  

