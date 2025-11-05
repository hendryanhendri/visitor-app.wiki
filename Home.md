🧾** VisitorForm Component**
**Overview**

VisitorForm is a responsive and intelligent visitor registration form used in the visitor management system.
It handles both new visitor registration and existing visitor check-in, automatically filling in known data and allowing only the necessary field (meet_with) to be edited.

✨ Features

✅ Auto-populates existing visitor data when found in the system.
✅ Responsive UI — works seamlessly on mobile, tablet, and desktop.
✅ Smart logic:
* New visitors → register and upload photo.
* Returning visitors → only fill “Meet With” field.
  * ✅ Clean, minimal design using TailwindCSS.
  * ✅ Smooth entry animation via Framer Motion.

`<html><head></head><body>
Prop | Type | Required | Description
-- | -- | -- | --
imageBlob | Blob | ✅ | Captured image from webcam (for new visitors).
onRegister | (name: string) => void | ✅ | Callback triggered when registration or check-in is successful.
existingData | { visitor_id: number; name: string; email: string; address: string; } | ❌ | Optional existing visitor data fetched from backend.

</body></html>`