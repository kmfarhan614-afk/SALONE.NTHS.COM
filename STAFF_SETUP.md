# How to Add Your Staff Photos and Information

## Overview
Your New Trimmer website now has two places to display your 5 staff members:
1. **Home Page** - Team section with 5 staff cards
2. **Staff Page** (staff.html) - Dedicated team page with full details

## Adding Staff Information

### Method 1: Using the JavaScript Function (Recommended)

Both pages have a JavaScript function that makes it easy to update staff information. Here's how to use it:

#### Step 1: Prepare Your Photos
- Save your 5 staff photos in a folder (e.g., `/images/staff/`)
- Recommended photo size: 400x300 pixels or larger
- Supported formats: JPG, PNG, WebP

#### Step 2: Update the JavaScript

**For Home Page (index.html):**
Find the script section at the bottom and uncomment/modify these lines:

```javascript
// Example: Uncomment and modify with your staff information
updateStaffMember(1, "Sarah Johnson", "Senior Stylist", "images/staff/photo1.jpg");
updateStaffMember(2, "Maria Garcia", "Beauty Specialist", "images/staff/photo2.jpg");
updateStaffMember(3, "Emma Wilson", "Hair Colorist", "images/staff/photo3.jpg");
updateStaffMember(4, "Jessica Lee", "Makeup Artist", "images/staff/photo4.jpg");
updateStaffMember(5, "Amanda Brown", "Nail Technician", "images/staff/photo5.jpg");
```

**For Staff Page (staff.html):**
Find the script section at the bottom and uncomment/modify the same lines.

#### Step 3: Replace with Your Information

Replace the example data with your actual staff information:
- **Number**: 1-5 (staff member position)
- **Name**: Full name of the staff member
- **Title**: Job title/position (e.g., "Senior Stylist", "Beauty Specialist")
- **Photo URL**: Path to the staff member's photo

### Example Implementation

```javascript
updateStaffMember(1, "John Smith", "Senior Hair Stylist", "images/staff/john.jpg");
updateStaffMember(2, "Lisa Chen", "Beauty & Makeup Specialist", "images/staff/lisa.jpg");
updateStaffMember(3, "Maria Rodriguez", "Hair Colorist", "images/staff/maria.jpg");
updateStaffMember(4, "Emma Thompson", "Nail Technician", "images/staff/emma.jpg");
updateStaffMember(5, "Sophie Martin", "Skincare Specialist", "images/staff/sophie.jpg");
```

## File Structure for Photos

Create this folder structure in your project:

```
salone.nths.com/
├── images/
│   └── staff/
│       ├── photo1.jpg
│       ├── photo2.jpg
│       ├── photo3.jpg
│       ├── photo4.jpg
│       └── photo5.jpg
├── index.html
├── staff.html
└── ... (other files)
```

## Step-by-Step Instructions

### 1. Create Images Folder
- Create a new folder called `images` in your project root
- Inside `images`, create a subfolder called `staff`

### 2. Add Your Photos
- Place your 5 staff photos in the `images/staff/` folder
- Name them clearly (e.g., photo1.jpg, photo2.jpg, etc.)

### 3. Update index.html
- Open `index.html` in a text editor
- Find the `<script>` section near the bottom (around line 550+)
- Uncomment the `updateStaffMember()` lines
- Replace the example names, titles, and photo paths with your actual information

### 4. Update staff.html
- Open `staff.html` in a text editor
- Find the `<script>` section near the bottom
- Uncomment the `updateStaffMember()` lines
- Use the same information as index.html

### 5. Test Your Changes
- Open `index.html` in your browser
- Scroll to the "Meet Our Expert Team" section
- Verify that all staff photos and information display correctly
- Click "View Full Team" to go to the staff page
- Verify the staff page displays all information correctly

## Photo Requirements

- **Format**: JPG, PNG, or WebP
- **Minimum Size**: 300x300 pixels
- **Recommended Size**: 400x300 pixels or 500x400 pixels
- **File Size**: Keep under 500KB for faster loading
- **Aspect Ratio**: Square (1:1) or slightly wider (4:3)

## Customization Options

### Change Staff Descriptions
To add custom descriptions for each staff member, edit the HTML directly:

**In index.html**, find the team section and modify:
```html
<div class="team-card-home">
    <div class="team-photo-home" id="photo1">👤</div>
    <div class="team-info-home">
        <div class="team-name-home" id="name1">Staff Member 1</div>
        <div class="team-title-home" id="title1">Position</div>
    </div>
</div>
```

### Add More Details
If you want to add descriptions or specialties, you can modify the staff.html page directly to include additional information in the HTML.

## Troubleshooting

### Photos Not Showing
- Check that the file path is correct
- Verify the image file exists in the correct folder
- Make sure the filename matches exactly (case-sensitive on some systems)
- Check browser console for error messages (F12 → Console)

### Text Not Updating
- Make sure you uncommented the `updateStaffMember()` lines
- Check for typos in the function calls
- Verify the staff member number (1-5) is correct
- Clear browser cache (Ctrl+Shift+Delete) and refresh

### Photos Look Stretched
- Ensure your photos are the correct aspect ratio
- The CSS uses `object-fit: cover` which crops to fit the container
- Square photos (1:1) work best

## Next Steps

1. Prepare your 5 staff photos
2. Create the `images/staff/` folder structure
3. Copy your photos to the folder
4. Update the JavaScript in both index.html and staff.html
5. Test in your browser
6. Share the website with your clients!

## Questions?

If you need help with:
- Photo editing or resizing
- Uploading files to a web server
- Customizing staff information further
- Adding more staff members

Just let me know and I can help!

---

**Last Updated**: May 17, 2026
**Version**: 1.0
