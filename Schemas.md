Below are the schemas for the user login (light for quick loading) and additional profile information.

```import mongoose from 'mongoose';
const { Schema } = mongoose;

const UserID = new Schema({
  _id: {
    type: String, 
    required: true
  }, // UUID
  passHash: {
    type: String, 
    required: false
  }, 
  profPic: {
    type: String, 
    required: false
  }, // url to profile pic
  altAuth: {
    type: JSON, 
    required: false
  },
  userEmail: {
    type: String, 
    required: false
  }, // if using oAuth, this field will be populated via different means, so when user signs up wit oAuth, this will not be filled til after completed.
  userName: {
    type: String, 
    required: true
  }
});

const UserProfile = new Schema({
  User_id: {
    type: mongoose.Schema.Types.ObjectId,
    required: true
  },
  langPref: {
    type: String,
    required: false,
  },
  faveGenres: {
    type: Array, // Array of UUID strings for genre model.
    ref: "Genre", 
    required: false,
  },
  faveShows: {
    type: Array, // Array of UUID strings of user's best-rated shows
    ref: "Show",
    required: false,
  },
  faveMovies: {
    type: Array, // Array of UUID strings of user's best-rated movies
    ref: "Movie", 
    required: false,
  },
  allUserRated: {
    type: Array, // Array of UUID strings of user's rated shows and/or movies
    ref: "Show",
    required: false,
  },
  allUserRevs: {
    type: Array, // Array of Objects containing the Show UUID as the key, the reviews and star ratings as the contents
    ref: "Review",
    required: false,
  },
  userTags: {
    type: Array, // Array of Objects containing User-defined tags/shelves by which they can additionally organize their viewed items
    ref: "UserTag",
  },
  watchedSeries: {
    type: Array, 
    ref: "Show",
    required: false,
  },
  seriesToWatch: {
    type: Array, // Array of UUID strings of user's speculation shows
    ref: "Show",
    required: false,
  },
  watchedMovies: {
    type: Array, // Array of UUID strings of user's watched movies
    ref: "Movie", // or should be Movies?
    required: false,
  },
  moviesToWatch: {
    type: Array, // Array of UUID strings of user's speculation movies
    ref: "Movie", // or should be Movies?
    required: false,
  },
  userFriends: {
    type: Array, // Array of UUID strings of other users
  },
});