# WebRTC Upstream

Pulls from [upstream](https://webrtc.googlesource.com/src/) happen every several milestone releases.

The original branch heads for the upstream can be found at: https://chromiumdash.appspot.com/branches

When updating from upstream, a new release branch (e.g. m104_release) is created as a copy of the upstream milestone release, and the commits from the previous release branch are rebased/cherry-picked on top, resolving any conflicts in the process. This release branch will become the new default branch on github.