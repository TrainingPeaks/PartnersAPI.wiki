This page outlines what we will be validating before your API credentials are promoted to production.

## General validation
* Access granted users and their scopes used
* Unused scopes
* User-Agent header (https://github.com/TrainingPeaks/PartnersAPI/wiki#api-requests)
* Successful API requests

## events:write validation
* All expected event types has been tested
* Events are displayed in TrainingPeaks UI

## file:write validation
* Files were successfully uploaded
* UploadClient is appropriately set
* Files uploaded were processed
* Workouts are displayed in TrainingPeaks UI

## metrics:read validation
* Tested for all expected user types (coaches, premium athletes, basic athletes, premium trial athletes)

## metrics:write validation
* UploadClient is appropriately set
* All expected metrics types has been tested
* Metrics are displayed in TrainingPeaks UI

## workouts:plan validation
* Basic athletes should not be trying to create/update future planned workouts

## workouts:read validation
* Tested for all expected user types (coaches, premium athletes, basic athletes, premium trial athletes)

## workouts:details validation
* Basic athletes should not be trying to call details API endpoints

## Website/app validation
* Reference to TrainingPeaks should be following guideline outlined [in our media kit documentation](https://www.trainingpeaks.com/media/)