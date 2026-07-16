# UP Live Bus - College Bus Real-Time Tracking System

A comprehensive full-stack solution for real-time bus tracking, route management, seat allocation, and notifications for college transportation.

## 🚀 Features

✅ **Real-time GPS Tracking** - Live bus location updates
✅ **Live Notifications** - Push notifications for bus arrivals, delays
✅ **Route Management** - Create and manage bus routes with multiple stops
✅ **Seat Capacity Management** - Track available and occupied seats
✅ **Error Correction & Logging** - Comprehensive error tracking
✅ **Web Dashboard** - React-based responsive interface
✅ **Mobile App** - React Native cross-platform app
✅ **WebSocket Support** - Real-time communication
✅ **PostgreSQL Database** - Robust relational database
✅ **JWT Authentication** - Secure token-based auth

## Quick Start

### Backend
```bash
cd backend
pip install -r requirements.txt
python app.py
```
Server runs on `http://localhost:5000`

### Frontend
```bash
cd frontend
npm install
npm start
```
App runs on `http://localhost:3000`

### Mobile
```bash
cd mobile
npm install
npm start
```

## Tech Stack

- **Backend**: Python Flask, Flask-SocketIO
- **Frontend**: React.js, Leaflet Maps
- **Mobile**: React Native
- **Database**: PostgreSQL
- **Real-time**: WebSocket (Socket.IO)
- **Auth**: JWT

## Database Setup

```bash
# Create PostgreSQL database
psql -U postgres

CREATE DATABASE college_bus_tracking;
CREATE USER bus_user WITH PASSWORD 'secure_password';
ALTER ROLE bus_user SET client_encoding TO 'utf8';
GRANT ALL PRIVILEGES ON DATABASE college_bus_tracking TO bus_user;
\q
```

## Documentation

See `docs/API.md` for API documentation.
See `database/schema.sql` for database schema.

## API Endpoints

### Auth
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile

### Buses
- `GET /api/buses` - Get all buses
- `GET /api/buses/<id>` - Get bus details
- `POST /api/buses` - Create bus (admin)

### Routes
- `GET /api/routes` - Get all routes
- `GET /api/routes/<id>` - Get route details

### Tracking
- `POST /api/tracking/update` - Update bus location (driver)
- `GET /api/tracking/<bus_id>/current` - Get current location

### Seats & Bookings
- `GET /api/seats/<bus_id>/availability` - Get seat availability
- `POST /api/seats/<bus_id>/book` - Book a seat
- `GET /api/seats/bookings` - Get user bookings

### Notifications
- `GET /api/notifications` - Get notifications
- `PUT /api/notifications/<id>/read` - Mark as read

## User Roles

- **Student**: Book seats, view tracking
- **Driver**: Update bus location
- **Admin**: Manage buses, routes, send notifications

## Environment Variables

Create `.env` file:
```
FLASK_ENV=development
FLASK_DEBUG=True
SECRET_KEY=your-secret-key
DATABASE_URL=postgresql://bus_user:secure_password@localhost:5432/college_bus_tracking
JWT_SECRET_KEY=your-jwt-secret
GOOGLE_MAPS_API_KEY=your-api-key
REDIS_URL=redis://localhost:6379/0
LOG_LEVEL=INFO
```

## Features Explained

### Real-Time Tracking
- GPS coordinates updated continuously
- WebSocket connections for live updates
- Location history maintained
- Speed and accuracy tracking

### Notifications
- Push notifications for bus arrivals
- SMS notifications via Twilio
- In-app notification center
- Broadcast announcements

### Route Management
- Multiple stops per route
- Estimated arrival times
- Distance calculation
- Route scheduling

### Seat Management
- Real-time occupancy tracking
- Availability percentage
- Seat reservation system
- Booking cancellation

### Error Handling
- Comprehensive error logging
- Error severity levels
- Stack trace recording
- Error resolution tracking

## WebSocket Events

### Client to Server
- `update_location` - Update bus location
- `connect` - Client connected
- `disconnect` - Client disconnected

### Server to Client
- `location_update` - Broadcast location update
- `notification` - Send notification
- `bus_status` - Bus status change
- `seat_update` - Seat availability change

## Security

- Passwords hashed with bcrypt
- JWT tokens for authentication
- CORS enabled for frontend communication
- Input validation on all endpoints
- Error messages don't expose sensitive info
- Database credentials in environment variables

## Performance

- WebSocket for real-time updates (instead of polling)
- Database indexing on frequently queried fields
- Pagination for list endpoints
- Lazy loading in mobile app

## Troubleshooting

### Backend
- `ModuleNotFoundError`: Run `pip install -r requirements.txt`
- `Database connection failed`: Check DATABASE_URL and PostgreSQL
- `Port 5000 already in use`: Change port in config.py

### Frontend
- `Cannot find module`: Run `npm install`
- `CORS error`: Check backend is running
- `Location services`: Enable browser geolocation

### Mobile
- `Android build fails`: Update Android SDK
- `Permissions denied`: Grant app permissions on device
- `WebSocket fails`: Check backend API URL

## License

MIT License - Educational purposes

## Support

For issues, please create an issue in GitHub repository.

## Future Enhancements

- [ ] Payment integration
- [ ] Advanced route optimization
- [ ] ML-based delay prediction
- [ ] Accessibility features
- [ ] Multi-language support
- [ ] Analytics dashboard
- [ ] Driver rating system
- [ ] Emergency alerts
