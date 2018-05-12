# Hackathon project: State Vector Sync

Members:
* Haitao Zhang
* Saurab Dulal
* Tianxiang Li
* Jeff Thompson

State Vector Sync Spec:
https://docs.google.com/document/d/1KcJQqIg73WwSBDYh_fJ0aSYYzM73YbJIE3fy8VAmhOk/edit?usp=sharing

Original API for ChronoSync2013: http://named-data.net/doc/ndn-ccl-api/chrono-sync2013.html . This uses the Common Client Libraries (NDN-CPP, PyNDN, NDN-JS and jNDN) https://named-data.net/codebase/platform/ndn-ccl/ 

Previous VectorSync implementation by Wentao Shang: https://github.com/wentaoshang/

## API

    /**
     * Create a new StateVectorSync2018 to communicate using the given face.
     * Register the applicationBroadcastPrefix to receive sync notification
     * interests.
     * @param onReceivedStateVector When StateVectorSync receives a state
     * vector, this calls onReceivedStateVector(stateVector) where stateVector
     * is the list of SyncState of only the members whose sequence number has
     * increased from the previous onReceivedStateVector callback. The callback
     * should send interests to fetch the application data for the sequence
     * numbers in the sync state.
     * NOTE: The library will log any exceptions thrown by this callback, but for
     * better error handling the callback should catch and properly handle any
     * exceptions.
     * @param onInitialized This calls onInitialized() when the first state
     * vector is received.
     * NOTE: The library will log any exceptions thrown by this callback, but for
     * better error handling the callback should catch and properly handle any
     * exceptions.
     * @param memberDataPrefix The prefix used by this application instance
     * for application data and to identify this member. (If the application uses
     * a new session number on startup, it needs to include this in the
     * memberDataPrefix.) For example, "/my/local/prefix/ndnchat4/0K4wChff2v/123".
     * In the state vector, this member is identified by the string
     * memberDataPrefix.toUri().
     * @param applicationBroadcastPrefix The broadcast name prefix including the
     * application name. For example, "/ndn/broadcast/ChronoChat-0.3/ndnchat1".
     * This makes a copy of the name.
     * @param face The Face for calling registerPrefix and expressInterest. The
     * Face object must remain valid for the life of this StateVectorSync2018
     * object.
     * @param keyChain The key chain to sign a data packet (not to sign a
     * notification interest with HMAC).
     * @param signingParams The signing parameters to sign a data packet (not to
     * sign a notification interest with HMAC).
     * @param hmacKey The shared key for signing notification interests with
     * HmacWithSha256.
     * @param notificationInterestLifetime The interest lifetime in milliseconds
     * for notification interests.
     * @param onRegisterFailed If failed to register the prefix to receive
     * interests for the applicationBroadcastPrefix, this calls
     * onRegisterFailed(applicationBroadcastPrefix).
     * NOTE: The library will log any exceptions thrown by this callback, but for
     * better error handling the callback should catch and properly handle any
     * exceptions.
     * @param previousSequenceNumber (optional) The previously published sequence
     * number for the same memberDataPrefix. In case the memberDataPrefix
     * does not already include a unique session number, this can be used by the
     * application to restore the state from a previous use. If omitted, this
     * uses -1 so that the next published sequence number is 0.
     */
    StateVectorSync2018
      (const OnReceivedSyncState& onReceivedSyncState,
       const OnInitialized& onInitialized, const Name& memberDataPrefix,
       const Name& applicationBroadcastPrefix, Face& face, KeyChain& keyChain, 
       const SigningInfo& signingParams, const Blob& hmacKey,
       Milliseconds notificationInterestLifetime,
       const OnRegisterFailed& onRegisterFailed, int previousSequenceNumber = -1)

    /**
     * Get a copy of the current list of the Name URI for each member data
     * prefix (which is the member ID). You can use these in 
     * getMemberSequenceNo(). This includes the prefix for this user.
     * @param prefixes This clears the vector and adds a copy of each member
     * data prefix.
     */
    void
    getMemberDataPrefixes(std::vector<std::string>& prefixes) const;

    /**
     * Get the current sequence number for the given memberDataPrefix in the
     * current state vector.
     * @param memberDataPrefix The member data prefix as a Name URI string.
     * @return The current sequence sequence number for the member, or -1 if the
     * memberDataPrefix is not in the state vector.
     */
    int
    getMemberSequenceNo(const std::string& memberDataPrefix) const;

    /**
     * Increment the sequence number and send a new notification interest where
     * the name is the applicationBroadcastPrefix + the encoding of the new
     * state vector. Use the hmacKey given to the constructor to sign with
     * HmacWithSha256.
     * After this, your application should publish the content for the new
     * sequence number. You can get the new sequence number with getSequenceNo().
     */
    void
    publishNextSequenceNo();

    /**
     * Get the sequence number of the latest data published by this application
     * instance.
     * @return The sequence number.
     */
    int
    getSequenceNo() const;

    /**
     * A SyncState holds the entries of a state vector which is passed to the
     * onReceivedSyncState callback which was given to the StateVectorSync2018
     * constructor.
     */
    class SyncState {
    public:
      /**
       * Get the member data prefix.
       * @return The member data prefix as a Name URI string (which is also
       * the member ID).
       */
      const std::string&
      getDataPrefix() const;

      /**
       * Get the sequence number for this member.
       * @return The sequence number.
       */
      int
      getSequenceNo() const { return sequenceNo_; }
    };

