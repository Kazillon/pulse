# Pulse

An open-source music project for Garmin smartwatches.

Pulse is being explored for the Garmin Venu Sq Music Edition, with the long-term goal of making music control and listening more flexible.

## Project status

Early research. No working app has been built yet.

## First milestones

1. Confirm the Venu Sq Music Edition's Connect IQ capabilities.
2. Set up the Garmin Connect IQ SDK and build a minimal watch app.
3. Test installation and basic interaction on the watch.
4. Investigate whether a phone companion can safely and reliably integrate with music services such as Spotify.
5. Choose a realistic first release based on what the Garmin and music-service APIs permit.

## Important technical boundary

Garmin's Audio Content Provider model is designed around selecting and syncing audio to the watch for offline playback. A live Spotify-style streaming experience is a separate problem and should not be assumed possible through that model.

Pulse will not claim Spotify support until the required APIs, permissions, and service terms have been verified.

## Development

The watch app is intended to use Garmin Connect IQ and Monkey C. Development setup and supported device targets are still being verified.

## License

No license has been selected yet.
