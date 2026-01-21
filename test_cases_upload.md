# Video Upload Test Cases

## TC_UPLOAD_001
- **Title:** Less than 3 seconds
- **Test Type:** Negative
- **Preconditions:** User must be logged in and uploading a video
- **Test Data:** 2 second video file
- **Expected Result:** FAIL
- **Priority:** Low

---

## TC_UPLOAD_002
- **Title:** More than 10 Minutes
- **Test Type:** Negative
- **Preconditions:** User must be logged in and uploading a video
- **Test Data:** 10 minute 67 second video file (11:07 total)
- **Expected Result:** FAIL
- **Priority:** Low

---

## TC_UPLOAD_003
- **Title:** Password length while creating account
- **Test Type:** Black Box
- **Preconditions:** User must be creating a password during account creation
- **Test Data:** 67 characters (otherwise follows password rules)
- **Expected Result:** FAIL
- **Priority:** Medium

---

## TC_UPLOAD_004
- **Title:** Ensure caption is required for video
- **Test Type:** Edge Case
- **Preconditions:** User must be logged in, posting a video or photo, and attempting to create a caption
- **Test Data:** " " (empty space only)
- **Expected Result:** FAIL
- **Priority:** Low

---

## TC_UPLOAD_005
- **Title:** Attempt to upload corrupted file
- **Test Type:** Edge Case
- **Preconditions:** User must be logged in with a corrupted file ready to upload
- **Test Data:** Corrupted video file
- **Expected Result:** FAIL
- **Priority:** High

---

## TC_UPLOAD_006
- **Title:** Scrolling functionality
- **Test Type:** Black Box
- **Preconditions:** User must be logged in and on the home screen
- **Test Data:** Attempt to scroll through content
- **Expected Result:** PASS
- **Priority:** High

---

## TC_UPLOAD_007
- **Title:** Username length at maximum boundary
- **Test Type:** Boundary
- **Preconditions:** User must be creating an account at the username creation step
- **Test Data:** 24 character username
- **Expected Result:** PASS
- **Priority:** Medium

---

## TC_UPLOAD_008
- **Title:** Accept MP4 file format
- **Test Type:** Positive
- **Preconditions:** User must be logged in and uploading a video
- **Test Data:** Upload Slow_ride_foghat.mp4
- **Expected Result:** PASS
- **Priority:** Medium

---

## TC_UPLOAD_009
- **Title:** Check video minimum boundary
- **Test Type:** Boundary
- **Preconditions:** User must be logged in and uploading a video
- **Test Data:** Exactly 4 second video
- **Expected Result:** PASS
- **Priority:** Medium

---

## TC_UPLOAD_010
- **Title:** Allow 250MB video to be uploaded
- **Test Type:** Positive
- **Preconditions:** User must be logged in and uploading a video exactly 250MB
- **Test Data:** A 250MB video file
- **Expected Result:** PASS
- **Priority:** Medium