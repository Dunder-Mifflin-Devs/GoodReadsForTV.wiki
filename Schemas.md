Below are the schemas for our application: User, Profile, Series, Episode, Review

```
const { Schema } = mongoose;

const User = new Schema({
  _id: {
    type: mongoose.Schema.Types.ObjectId,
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

const Profile = new Schema({
  _id: {
    type: mongoose.Schema.Types.ObjectId,
    required: true
  },
  langPref: {
    type: String,
    required: false,
  },
  favoriteGenres: {
    type: Array, // Array of strings for genre.
    required: false,
  },
  favoriteMedia: {
    // Object containing the type of media containing array of favorites
    series: [{ type: Schema.Types.ObjectId, ref: "Series" }],
    episodes: [{ type: Schema.Types.ObjectId, ref: "Episode" }],
    movies: [{ type: Schema.Types.ObjectId, ref: "Movie" }],
    required: false
  },
  watchedMedia: {
    // Object containing the type of media containing array of watched
    series: [{ type: Schema.Types.ObjectId, ref: "Series" }],
    episodes: [{ type: Schema.Types.ObjectId, ref: "Episode" }],
    movies: [{ type: Schema.Types.ObjectId, ref: "Movie" }],
    required: false
  },
  toWatchMedia: {
    // Object containing the type of media containing array of watched
    series: [{ type: Schema.Types.ObjectId, ref: "Series" }],
    episodes: [{ type: Schema.Types.ObjectId, ref: "Episode" }],
    movies: [{ type: Schema.Types.ObjectId, ref: "Movie" }],
    required: false
  },
  userTags: {
    // Object containing the type of media containing objects with the name of the tag and a list of media
    series: [{
      tag: String,
      list: [{
        type: Schema.Types.ObjectId, ref: "Series"
      }]
    }],
    episodes: [{
      tag: String,
      list: [{
        type: Schema.Types.ObjectId, ref: "Episode"
      }]
    }],
    movies: [{
      tag: String,
      list: [{
        type: Schema.Types.ObjectId, ref: "Movie"
      }]
    }],
    required: false
    // example: 
    // {
    //   series: [ { tag: 'sci fi worth watching', list: ['UUID', 'UUID', 'UUID'] } ],
    //   episodes: [],
    // }
    // let taggedList = user(colin).userTags.series.find(x => x.tag === 'sci fi worth watching').list
  },
  userFriends: (
    // Array of UUID strings of other users
    [{ type: Schema.Types.ObjectId, ref: "User" }]
  ),
}); 

const Series = new Schema({
  _id: Schema.Types.ObjectId,
  title: { type: String, required: true },
  genre: [String],
  languages: [String],
  coverPhoto: String, // link to the cover photo, "Poster" on OMDB
  ageRating: String,
  releaseDate: Date,
  writers: [String],
  directors: [String],
  actors: [String],
  synopsis: String,
  seasons: [Number], // seems silly, but there might be edge cases where storing as individual seasons will work better than having a total number of seasons. 
  runtime: Number, // number of minutes
  ratingSum: { type: Number, required: true, default: 0 }, // will be essential for certain calculations
  ratingCount: { type: Number, required: true, default: 0 },
  trailers: [String], // array of links
  networks: [String], // to allow for shows on multiple networks or releases, e.g. Arrested Development. Future feature
  streamSource: [String], // String of streaming platform, e.g. Netflix. Future feature
  updateHistory: [{ date: Date, source: String }], // To allow history of data, i.e. When was this last updated, and where is the information from?
})

const Episode = new Schema({
  _id: Schema.Types.ObjectId,
  series: {type: Schema.Types.ObjectId, ref: "Series", required: true},
  season: {Number, required: true },
  episode: {Number, required: true },
  title: { type: String, required: true },
  languages: [String],
  coverPhoto: String,
  ageRating: String,
  releaseDate: Date,
  writers: [String],
  directors: [String],
  actors: [String],
  synopsis: String,
  runtime: Number,
  ratingSum: { type: Number, required: true, default: 0 },
  ratingCount: { type: Number, required: true, default: 0 },
  updateHistory: [{ date: Date, source: String }],
})

const Review = new Schema({
  _id: Schema.Types.ObjectId,
  author: { type: Schema.Types.ObjectId, ref: "User", required: true },
  media: { type: Schema.Types.ObjectId, ref: "docModel", required: true },
  rating: { type: Number, required: true }, // 1-5 
  title: String, // title of review
  content: String, // body of review
  docModel: {
    type: String,
    required: true,
    enum: ["Series", "Episode", "Movie"] // this lets the media ref be of any of the listed
  }
})

```

changes from old schema:

* consolidated favorite / rated / watched arrays for each media into favoriteMedia, ratedMedia, watchedMedia objects
* updated ref and type to fit Schema.Types.ObjectId syntax
* deleted allUserRevs and rated as reviews will be their own collection
* changed favoriteGenres to be simple string instead of referenceing genre model
* changed schema names to User and Profile for clarity 
* changed schema names to singular to follow mongoose syntax

Schema from before 8/18/23 documented for posterity

---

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