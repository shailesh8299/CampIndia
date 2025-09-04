# 🏕️ CampIndia

**Discover Amazing Campgrounds Across Incredible India**

CampIndia is a full-stack web application that helps camping enthusiasts discover, review, and share campgrounds across India. From the majestic Himalayas to serene beaches, find your perfect camping adventure!

![CampIndia Homepage](https://img.shields.io/badge/Status-Active-brightgreen) ![Node.js](https://img.shields.io/badge/Node.js-v14+-green) ![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248)

## ✨ Features

### 🌟 Core Functionality

### 🎨 User Experience

### 🛡️ Technical Features

## 🚀 Quick Start

### Prerequisites
  - **Option A**: [MongoDB Community Server](https://www.mongodb.com/try/download/community) (Local installation)
  - **Option B**: [MongoDB Atlas](https://www.mongodb.com/atlas) (Free cloud database)

### Installation

1. **Clone the repository**
   ```bash
   
   cd CampIndia
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up your database**
   
   **Option A: Local MongoDB**
   - Install and start MongoDB on your system
   - The app will automatically connect to `mongodb://127.0.0.1:27017/yelp-camp`
   
   **Option B: MongoDB Atlas (Recommended)**
   - Create a free account at [MongoDB Atlas](https://www.mongodb.com/atlas)
   - Create a new cluster and get your connection string
   - Create a `.env` file in the root directory:
     ```env
     MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/campindia
     ```

4. **Seed the database (optional but recommended)**
   ```bash
   node seeds/index.js
   ```

5. **Start the application**
   ```bash
   npm start
   ```

6. **Open your browser**
   ```
   http://localhost:3000
   ```

### 🚨 Troubleshooting

**Database Connection Issues:**

## 📁 Project Structure

```
CampIndia/
├── models/
│   └── campground.js          # Mongoose schema for campgrounds
├── views/
│   ├── layouts/
│   │   └── boilerplate.ejs    # Base template layout
│   ├── partials/
│   │   ├── navbar.ejs         # Navigation component
│   │   └── footer.ejs         # Footer component
│   ├── campgrounds/
│   │   ├── index.ejs          # All campgrounds listing
│   │   ├── show.ejs           # Individual campground details
│   │   ├── new.ejs            # Add new campground form
│   │   └── edit.ejs           # Edit campground form
│   ├── home.ejs               # Landing page
│   └── error.ejs              # Error page template
├── utils/
│   ├── catchAsync.js          # Async error handling wrapper
│   └── ExpressError.js        # Custom error class
├── seeds/
│   ├── index.js               # Database seeding script
│   ├── cities.js              # City data for seeding
│   ├── indianCities.js        # Indian cities data
│   └── seedHelpers.js         # Helper functions for seeding
├── app.js                     # Main application file
├── schemas.js                 # Joi validation schemas
└── package.json               # Project dependencies and scripts
```

## 🛠️ Technologies Used

### Backend

### Frontend

### Validation & Error Handling

### Development Tools

## 📡 API Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | Homepage |
| GET | `/campgrounds` | View all campgrounds |
| GET | `/campgrounds/new` | Show form to create new campground |
| POST | `/campgrounds` | Create a new campground |
| GET | `/campgrounds/:id` | Show specific campground |
| GET | `/campgrounds/:id/edit` | Show form to edit campground |
| PUT | `/campgrounds/:id` | Update a specific campground |
| DELETE | `/campgrounds/:id` | Delete a specific campground |

## 🎯 Key Features Breakdown

### Data Validation

### Error Handling

### Responsive Design

## 🔧 Configuration

### Database Configuration
```javascript
// For local development
mongoose.connect('mongodb://127.0.0.1:27017/yelp-camp')

// For production (MongoDB Atlas)
mongoose.connect(process.env.MONGODB_URI)
```

### Environment Variables (for production)
```env
MONGODB_URI=your_mongodb_atlas_connection_string
PORT=3000
```

## 🚀 Deployment

### Vercel Deployment
1. Install Vercel CLI: `npm i -g vercel`
2. Set up MongoDB Atlas for production database
3. Configure environment variables in Vercel dashboard
4. Deploy: `vercel --prod`

### Environment Setup for Production

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author




## 🙏 Acknowledgments


## 📊 Project Stats



**Happy Camping! 🏕️** Explore the beauty of India, one campground at a time.

## 📸 Screenshots

### Homepage
![Homepage](https://via.placeholder.com/800x400/FF6B35/FFFFFF?text=CampIndia+Homepage)

### Campgrounds Listing
![Campgrounds](https://via.placeholder.com/800x400/667EEA/FFFFFF?text=Campgrounds+Listing)

### Add New Campground
![Add Campground](https://via.placeholder.com/800x400/764BA2/FFFFFF?text=Add+New+Campground)


**Made with ❤️ for camping enthusiasts across India**
