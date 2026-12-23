# 1.9.1

- Update implementation of *LabbcatAdmin.uninstallSerialization* to reflect API updates.

# 1.9.0

- New LabbcatEdit functions:
  + *uploadParticipantAttributes* - upload participant attribute data from CSV file
  + *uploadTranscriptAttributes* - upload transcript attribute data from CSV file
  + *uploadTokenAnnotations* - upload annotated results CSV file, to insert/update/delete
    annotations for match tokens.
  + *uploadIntervalAnnotations* - upload annotated results CSV file, to insert/update/delete
    annotations for intervals.
  + *fragmentUpload* - start annotated fragment (e.g. TextGrid) upload
  + *fragmentUploadParameters* - finish annotated fragment upload
  + *fragmentUploadDelete* - delete annotated fragment upload
- New LabbcatAdmin functions:
  + *uploadSerialization* - upload a formatter module
  + *installSerialization* - install an uploaded formatter module
  + *uninstallSerialization* - uninstall a formatter module
  + *createElicitationTask* - functions for elicitation task administration
  + *readElicitationTasks*
  + *updateElicitationTask*
  + *deleteElicitationTask*
  + *elicitatationTaskUpload*
  + *readElicitationTaskResources*
  + *updateElicitationTaskResource*
  + *createElicitationTaskAttributeOption*
  + *readElicitationTaskAttributeOptions*
  + *updateElicitationTaskAttributeOption*
  + *deleteElicitationTaskAttributeOption*
  + *createDashboardItem* - functions for dashboard item administration
  + *readDashboardItems*
  + *updateDashboardItem*
  + *deleteDashboardItem*
  + *readEpisodes* - functions for transcript episode administration
  + *updateEpisode*
  
Requires LaBB-CAT version 20261103.1017

# 1.8.0

- New LabbcatView functions:
  + *changePassword* - change the current user's password
  + *resultsUpload* - reload CSV results for subsequent call to *getMatchAnnotations*
  + *intervalAnnotations* - Concatenates annotation labels for given labels contained in given time intervals
  + *getDashboardItems* - list available corpus statistics
  + *getDashboardItem* - get the value of a specific corpus statistic
  + *getCorpusInfo* - gets statistics about a given corpus
  + *getFragment* - gets a fragment of a transcript, as defined a given annotation
  + *getDictionaries* - Lists generic dictionaries published by layer managers
  + Functions for managing utterance correction: *utteranceForSuggestion*, *utteranceSuggestion* 
- Changed LabbcatView function:
  + *taskStatus* - now includes an 'options' parameter
- New LabbcatEdit functions:
  + Functions for managing utterance correction: *utteranceForCorrection*, *utteranceCorrection* 

Requires LaBB-CAT version 20250819.1454

# 1.7.0

- New LabbcatEdit functions for phased uploading of transcripts:
  + transcriptUpload - phase 1: upload a transcript file and associated media files
  + transcriptUploadParameters - phase 2: specify parameters for processing upladed trascript

Requires LaBB-CAT version 20250430.1200

# 1.6.0

- New LabbcatView function
  + *aggregateMatchingAnnotations* - Identifies a list of annotations and aggregates their labels
- New LabbcatEdit functions
  + *saveMedia* - saves the given media for the given transcript.
  + *saveEpisodeDocument* - adds the given document to the given transcript's episode documents.
  + *deleteMedia* - deletes media or episode document files.
- Changed LabbcatEdit function
  + GraphStore.newTranscript: rename mediaSuffix paramater as trackSuffix.
  
# 1.5.0

- New LabbcatEdit functions
  + *versionInfo* - gets version information of all components of LaBB-CAT
  + *saveParticipant* - add or update a participant record
  + *saveTranscript* - update transcript attributes
- New LabbcatView function
  + *readOnlyCategories* - lists attribute categories for read-only users

Requires LaBB-CAT version 20230508.1434

# 1.4.0

- Changed LabbcatView functions
  + *countAnnotations* - new maxOrdinal parameter
  + *getAnnotations* - new maxOrdinal parameter
  + *updateTranscript* - new suppressGeneration parameter

Requires LaBB-CAT version 20230202.1600

# v1.3.0

- New LabbcatView functions
  + *praat* - Process with Praat functionality, including formants with FastTrack.
  + *allUtterances* - Gets all utterances of given participants.
  
# v1.2.0

- Add LabbcatAdmin class with CRUD functions for
  + corpora
  + projects
  + roles
  + system attributes (RU operations only)
  + *saveLayer* (CU operations)
- New LabbcatView functions
  + *getSerializerDescriptors*
  + *getDeserializerDescriptors*
  + *getSystemAttribute*
  + *getUserInfo*

# v1.1.2

Make *newTranscript* parameters *mediaSuffix* and *episode* optional.

# v1.1.1

Refactored to remove confusing terminology and use class names that reflect LaBB-CAT user
authorization level. 

# v1.1.0

Includes:

- support for LaBB-CAT version 20200608.1507 API
- Labbcat.getTranscriptAttributes
- Labbcat.getParticipantAttributes
