# Preconditions
Node version: for BE >= 14.17.1 and for FE >= 22.11.0.

# Running the API.
1. Go to root directory.
2. Run `npm install`.
3. After install, run `npm run start`.

With this, localhost:3000 should run the BE.

## Running the API Unit tests
### Preconditions
Steps 1 and 2 from above were executed previously.
1. Run `npm run test`, tests should pass accordingly.

# Running the FE.
1. Go to root directory and navigate to `src/client`.
2. Run `npm install`.
3. After install, run `npm run start`.

With this, localhost:3000 should run the FE, is BE is running simultaneously, please use another PORT.

# Troubleshoot

I know this is not the best solution, i already provided insights in the techspec, but, you have to change manually the api URL value in the FE, for that, navigate to `src/client/src/utils` and in there, change the value for the localhost, for example `http://localhost:3000`
