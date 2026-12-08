# Rules

> [!WARNING]  
> Rule specific score is deprecated. A common score is used and defined in the [scoring](./Scoring.md) document.

Each rule has a classification tag.

**`Ethereum Alignment`:** Every rule should respect the Ethereum consensus specification. In other words, no rule should reject a message following a normal case of any Beacon duty.

**`SSV Alignment`:** Every rule should respect the SSV specification.


Rules are divided into the following types: Syntax, Semantics, QBFT Logic and Duty Logic.

## Types of prevented messages

Rules may prevent
- Malicious (try to mess with state transition).
- Invalid (e.g. bad sig).
- Seemingly honest but won't generate protocol state transition (e.g. delayed message after duty finished, duplicated message).

On the other hand, a valid message is a message that can be generated in a run (sequence of states) aligned with the Ethereum and SSV Protocol. We also restrict duplicated messages, not only by identical messages but also by accepting only one pre-consensus (if the duty allows it), one post-consensus message for each duty, and one of each QBFT message per duty and QBFT round.


## Properties

A set of rules should be:
- `Consistent`: any honest non-delayed messages should pass through every rule.
- `Complete`: if a message is approved by the whole set of rules, then it's also honest. In other words, no malicious message can pass through the set of rules.

The `quality` of a set of rules is defined as the ability to minimize the number of malicious messages tolerated without compromising the `Ethereum and the SSV specification`.


The goal is to define a consistent and complete set of rules with maximum quality.

## Code

Next, we present a high-level code for the message validation module. It contains functions for syntax, semantics, QBFT and duty logic rules. Some of its auxiliary functions are called but not described here. These functions are left for implementation.

### Error structure

First of all, we extend the `error` type to encompass the validation result. We present some basic error instances but implementation may extend it to encompass more detailed errors.

```go
type Error struct {
	text   string
	reject bool
}

func (e Error) Error() string {
	var sb strings.Builder
	sb.WriteString(e.text)

	return sb.String()
}

func (e Error) Reject() bool {
	return e.reject
}

func (e Error) Text() string {
	return e.text
}

var (
	ErrPubSubMessageHasNoData = Error{text: "pub-sub message has no data", reject: true}
	ErrPubSubDataTooBig       = Error{text: "pub-sub message data too big"}
	ErrUndecodableData        = Error{text: "undecodable data", reject: true}
	ErrMalformedPubSubMessage = Error{text: "pub-sub message is malformed", reject: true}
	ErrNilSignedSSVMessage    = Error{text: "decoded SignedSSVMessage is nil", reject: true}
	ErrNilSSVMessage          = Error{text: "SSVMessage is nil", reject: true}
	ErrSignatureVerification  = Error{text: "signature verification", reject: true}
	ErrSSVMessageDataTooBig   = Error{text: "SSVMessage.Data is too big"}
	ErrEmptyData 			  = Error{text: "SSVMessage.Data is empty", reject: true}

	ErrIncorrectTopic                          = Error{text: "incorrect topic"}
	ErrWrongDomain                             = Error{text: "wrong domain"}
	ErrNonExistentCommitteeID                  = Error{text: "non existent cluster ID"}
	ErrValidatorLiquidated                     = Error{text: "validator is liquidated"}
	ErrUnknownValidator                        = Error{text: "validator does not exist"}
	ErrValidatorNotAttesting                   = Error{text: "validator is not attesting"}
	ErrInvalidRole                             = Error{text: "invalid role", reject: true}
	ErrNoSigners                               = Error{text: "no signers", reject: true}
	ErrZeroSigner                              = Error{text: "zero signer ID", reject: true}
	ErrDuplicatedSigner                        = Error{text: "signer is duplicated", reject: true}
	ErrSignersNotSorted                        = Error{text: "signers are not sorted", reject: true}
	ErrSignersAndSignaturesWithDifferentLength = Error{text: "signers and signatures with different length", reject: true}
	ErrNoSignatures                            = Error{text: "no signatures", reject: true}
	ErrWrongRSASignatureSize                   = Error{text: "wrong RSA signature size", reject: true}
	ErrWrongBLSSignatureSize                   = Error{text: "wrong BLS signature size", reject: true}
	ErrSignerNotInCommittee                    = Error{text: "signer is not in committee", reject: true}
	ErrUnknownSSVMessageType                   = Error{text: "unknown SSV message type", reject: true}
	ErrEventMessage                            = Error{text: "event messages are not broadcast", reject: true}
	ErrDKGMessage                              = Error{text: "DKG messages are not supported", reject: true}

	ErrUnknownQBFTMessageType              = Error{text: "unknown QBFT message type", reject: true}
	ErrRoundTooHigh                        = Error{text: "round is too high for this role"}
	ErrDecidedWithSameSigners              = Error{text: "decided with the same signers as sent before"}
	ErrPrepareOrCommitWithFullData         = Error{text: "prepare or commit with full data", reject: true}
	ErrFullDataNotInConsensusMessage       = Error{text: "full data in message different than consensus", reject: true}
	ErrMismatchedIdentifier                = Error{text: "message ID mismatched", reject: true}
	ErrUnexpectedConsensusMessage          = Error{text: "unexpected consensus message for this role", reject: true}
	ErrSlotNotInTime					   = Error{text: "current time is not between duty's start time and +34(committee and aggregator) or +3(else) slots"}
	ErrEarlySlotMessage					   = Error{text: "message arrived too early for its slot"}
	ErrLateSlotMessage					   = Error{text: "message arrived too late for its slot"}

	ErrSignerNotLeader                     = Error{text: "signer is not leader", reject: true}
	ErrInvalidHash                         = Error{text: "root doesn't match full data hash", reject: true}
	ErrNonDecidedWithMultipleSigners       = Error{text: "non-decided with multiple signers", reject: true}
	ErrDecidedNotEnoughSigners             = Error{text: "decided signers size is less than quorum size", reject: true}
	ErrRoundAlreadyAdvanced                = Error{text: "signer has already advanced to a later round"}
	ErrEstimatedRoundNotInAllowedSpread	   = Error{text: "message round is too far from the estimated round"}
	ErrDuplicatedProposalWithDifferentData = Error{text: "duplicated proposal with different data", reject: true}
	ErrDuplicatedMessage				   = Error{text: "message is duplicated", reject: true}
	ErrZeroRound                           = Error{text: "round is zero", reject: true}
	ErrSlotAlreadyAdvanced          	   = Error{text: "signer already advanced to later slot"}
	ErrUnexpectedRoundChangeJustifications = Error{text: "message has a round-change justification but it's not a proposal or round-change", reject: true}
	ErrUnexpectedPrepareJustifications 	   = Error{text: "message has a prepare justification but it's not a proposal", reject: true}


	ErrPartialSigOneSigner              		= Error{text: "partial signature message with len(signers) != 1", reject: true}
	ErrTooManyPartialSignatureMessages  		= Error{text: "too many signatures in partial signature message", reject: true}
	ErrTripleValidatorIndexInPartialSignatures  = Error{text: "validator index appear 3 times in partial signature message", reject: true}
	ErrNoPartialSignatureMessages       		= Error{text: "no partial signature messages", reject: true}
	ErrInconsistentSigners              		= Error{text: "inconsistent signers", reject: true}
	ErrValidatorIndexMismatch           		= Error{text: "validator index mismatch"}
	ErrInvalidPartialSignatureType      		= Error{text: "invalid partial signature type", reject: true}
	ErrPartialSignatureTypeRoleMismatch 		= Error{text: "partial signature type and role don't match", reject: true}
	ErrInvalidPartialSignatureTypeCount 		= Error{text: "sent more partial signature messages of a certain type than allowed", reject: true}
	ErrPartialSignatureAlreadyReceived  		= Error{text: "signer's partial signature message of this type was already received from another peer"}

	ErrTooManyDutiesPerEpoch = Error{text: "too many duties per epoch"}
	ErrNoDuty                = Error{text: "no duty for this epoch"}
)
```

### The main structure, function and constant values

The main structure is the `MessageValidation` structure which has a `ValidatePubsubMessage` function to serve as a handle for the GossipSub extended validator.

```go

const (
	MaxMsgSize                               = 4945164
	maxConsensusMsgSize                      = 722412
	maxPartialSignatureMsgSize               = 144020
	maxSSVMessageDataSize                    = max(maxConsensusMsgSize, maxPartialSignatureMsgSize)
	PartialSignatureSize                     = 48
	MessageSignatureSize                     = 256
	SyncCommitteeSize                        = 512
	MaxSignaturesInSyncCommitteeContribution = 13
)

const (
	ClockErrorTolerance = 50 * time.Millisecond // clock error expected between nodes
	EarlyMessageMargin  = time.Second            // on top of ClockErrorTolerance, before a message's window opens
	LateMessageMargin   = 3 * time.Second        // on top of ClockErrorTolerance, after a message's deadline
)

type MessageValidation struct {
	selfPID peer.ID
	signatureVerifier types.SignatureVerifier
}

func (mv *MessageValidation) Validate(_ context.Context, _ peer.ID, pmsg *pubsub.Message) pubsub.ValidationResult {

	var peerState *PeerState
	var err error

	peerState = GetMessageValidationStateForPeer(pmsg.ReceivedFrom)

	err = mv.ValidateMessage(pmsg)

	// Verify signature if validation chain is successful
	if err == nil {
		err = mv.VerifyMessageSignature(pmsg)
	}

	// Update the signer's state
	if err == nil {
		mv.UpdateState(peerState, pmsg)
	}

	// Check error
	if err != nil {

		var valErr Error
		if errors.As(err, &valErr) {
			// Update state
			peerState.OnError(valErr)

			if valErr.Reject() {
				// Reject
				return pubsub.ValidationReject
			} else {
				// Ignore
				return pubsub.ValidationIgnore
			}
		} else {
			panic(err)
		}
	} else {
		return pubsub.ValidationAccept
	}
}

func (mv *MessageValidation) VerifyMessageSignature(pmsg *pubsub.Message) error {
	// Already verified
	signedSSVMessage := &types.SignedSSVMessage{}
	_ = signedSSVMessage.Decode(pmsg.Data)

	committeeMembers := make([]*types.CommitteeMember, 0)
	for _, signer := range signedSSVMessage.GetOperatorIDs() {
		signerPublicKey := GetPublicKeyFromOperator(signer)
		committeeMembers = append(committeeMembers, &types.CommitteeMember{
			OperatorID:        signer,
			SSVOperatorPubKey: signerPublicKey,
		})
	}

	err := mv.signatureVerifier.Verify(signedSSVMessage, committeeMembers)
	if err != nil {
		return ErrSignatureVerification
	}

	return nil
}
```


### Syntax Rules

The `ValidateMessage` function is the main function that initializes the validation chain with the syntax checks.


|           Verification           |                   Error                    | Classification |                                Explanation                                |
| -------------------------------- | ------------------------------------------ | -------------- | ------------------------------------------------------------------------- |
| Empty pubsub.Message.Data        | ErrPubSubMessageHasNoData                  | Reject         | pubsub.Message.Data must not be empty.                                    |
| Big pubsub.Message.Data          | ErrPubSubDataTooBig                        | Ignore         | pubsub.Message.Data must be below a size limit                            |
| Can't decode pubsub.Message.Data | ErrMalformedPubSubMessage                  | Reject         | pubsub.Message.Data must be decodable to SignedSSVMessage.                |
| Nil SignedSSVMessage             | ErrNilSignedSSVMessage                     | Reject         | SignedSSVMessage can't be nil.                                            |
| No signers                       | ErrNoSigners                               | Reject         | Len(SignedSSVMessage.OperatorIDs) must be >= 0.                           |
| No Signatures                    | ErrNoSignatures                            | Reject         | Len(SignedSSVMessage.Signatures) must be >= 0.                            |
| Wrong signature size             | ErrWrongRSASignatureSize                   | Reject         | $\forall i$ Len(SignedSSVMessage.Signatures[i]) must be of expected size. |
| Sorted signers                   | ErrSignersNotSorted                        | Reject         | SignedSSVMessage.OperatorIDs must be sorted.                              |
| Non-zero signers                 | ErrZeroSigner                              | Reject         | $\forall i$ SignedSSVMessage.OperatorIDs[i] must not be 0.                |
| Unique signers                   | ErrDuplicatedSigner                        | Reject         | SignedSSVMessage.OperatorIDs must have unique values.                     |
| Len(signers) = Len(signatures)   | ErrSignersAndSignaturesWithDifferentLength | Reject         | The number of signers and signatures must match                           |
| Nil SSVMessage                   | ErrNilSSVMessage                           | Reject         | SignedSSVMessage.SSVMessage can't be nil.                                 |
| Empty SSVMessage.Data            | ErrEmptyData                               | Reject         | SSVMessage.Data can't be empty.                                           |
| Big SSVMessage.Data              | ErrSSVMessageDataTooBig                    | Ignore         | SSVMessage.Data must be below a size limit.                               |
| Can't decode SSVMessage.Data     | ErrUndecodableData                         | Reject         | SSVMessage.Data must be decodable.                                        |
| Can't decode QBFT Justification  | ErrUndecodableData                         | Reject         | A qbft.Message must have decodable justifications.                        |


```go

func (mv *MessageValidation) ValidateMessage(pmsg *pubsub.Message) error {
	// Validation Chain: Syntax -> Semantics -> QBFT Semantics | Partial Signature Semantics -> QBFT Logic -> Duty Rules
	return mv.ValidateSyntax(pmsg)
}

func (mv *MessageValidation) ValidateSyntax(pmsg *pubsub.Message) error {

	// Syntax validation

	/*
		Messages structures and checks (->)

			// PubSub Message
			type Message struct {
				*pb.Message
				ID
				ReceivedFrom
				ValidatorData
				Local
			}
			// pb.Message
				type Message struct {
				From
				Data -> Not empty, Size limit, Decodable to SignedSSVMessage
				Seqno
				Topic
				Signature
				Key
				XXX_NoUnkeyedLiteral
				XXX_unrecognized
				XXX_sizecache
			}
			type SignedSSVMessage struct { -> Can't be nil
				Signatures  [][]byte -> Len > 0, Signature size
				OperatorIDs []OperatorID -> Len > 0, Unique signers, Sorted, Signer not 0, Len = Len(signatures),
				SSVMessage  *SSVMessage -> Can't be nil
				FullData    []byte
			}
			type SSVMessage struct {
				MsgType MsgType
				MsgID   MessageID
				Data 	[]byte -> Non empty, Size limit, Decodable to qbft.Message or types.PartialSignatureMessages
			}
			type Message struct {
				MsgType    				 MessageType
				Height     				 Height
				Round      				 Round
				Identifier 				 []byte
				Root                     [32]byte
				DataRound                Round
				RoundChangeJustification [][]byte -> Decodable to []SignedSSVMessage
				PrepareJustification     [][]byte -> Decodable to []SignedSSVMessage
			}
	*/

	// Rule: Pubsub.Message.Message.Data must not be empty and respect size upper limit
	if err := ValidatePubSubMessage(pmsg); err != nil {
		return err
	}

	// Rule: Pubsub.Message.Message.Data decoding
	signedSSVMessage := &types.SignedSSVMessage{}
	if err := signedSSVMessage.Decode(pmsg.Data); err != nil {
		return ErrMalformedPubSubMessage
	}

	// Rule: SignedSSVMessage cannot be nil
	if signedSSVMessage == nil {
		return ErrNilSignedSSVMessage
	}

	// Rule: Must have at least one signer
	if len(signedSSVMessage.OperatorIDs) == 0 {
		return ErrNoSigners
	}

	// Rule: Must have at least one signature
	if len(signedSSVMessage.Signatures) == 0 {
		return ErrNoSignatures
	}

	// Rule: Signature size
	for _, sig := range signedSSVMessage.Signatures {
		if len(sig) != MessageSignatureSize {
			return ErrWrongRSASignatureSize
		}
	}

	// Rule: Signers must be sorted
	if !slices.IsSorted(signedSSVMessage.OperatorIDs) {
		return ErrSignersNotSorted
	}

	// Rule: Signer can't be zero
	for _, signer := range signedSSVMessage.OperatorIDs {
		if signer == 0 {
			return ErrZeroSigner
		}
	}

	// Rule: Signers must be unique
	var prevSigner spectypes.OperatorID
	for _, signer := range signedSSVMessage.OperatorIDs {
		if signer == prevSigner {
			return ErrDuplicatedSigner
		}
		prevSigner = signer
	}

	// Rule: Len(Signers) must be equal to Len(Signatures)
	if len(signedSSVMessage.OperatorIDs) != len(signedSSVMessage.Signatures) {
		return ErrSignersAndSignaturesWithDifferentLength
	}

	// Rule: SSVMessage cannot be nil
	if signedSSVMessage.SSVMessage == nil {
		return ErrNilSSVMessage
	}

	// Rule: SSVMessage.Data must not be empty
	if len(signedSSVMessage.SSVMessage.Data) == 0 {
		return ErrEmptyData
	}

	// SSVMessage.Data must respect the size limit
	if len(signedSSVMessage.SSVMessage.Data) > maxSSVMessageDataSize {
		return ErrSSVMessageDataTooBig
	}

	switch signedSSVMessage.SSVMessage.MsgType {
	case types.SSVConsensusMsgType:
		// Rule: SSVMessage.Data decoding
		var qbftMessage qbft.Message
		if err := qbftMessage.Decode(signedSSVMessage.SSVMessage.Data); err != nil {
			return ErrUndecodableData
		}

		// Rule: Message.RoundChangeJustification or Message.PrepareJustification decoding
		if _, err := qbftMessage.GetPrepareJustifications(); err != nil {
			return ErrUndecodableData
		}
		if _, err := qbftMessage.GetRoundChangeJustifications(); err != nil {
			return ErrUndecodableData
		}

	case types.SSVPartialSignatureMsgType:
		// Rule: SSVMessage.Data decoding
		var partialSignatureMessages types.PartialSignatureMessages
		if err := partialSignatureMessages.Decode(signedSSVMessage.SSVMessage.Data); err != nil {
			return ErrUndecodableData
		}
	}

	return mv.ValidateSemantics(pmsg.ReceivedFrom, signedSSVMessage, pmsg.GetTopic())
}

func (mv *MessageValidation) ValidatePubSubMessage(pmsg *pubsub.Message) error {
	// Rule: Pubsub.Message.Message.Data must not be empty
	if len(pmsg.Data) == 0 {
		return ErrPubSubMessageHasNoData
	}

	// Rule: Pubsub.Message.Message.Data size upper limit
	if float64(len(pmsg.Data)) > MaxMsgSize {
		return ErrPubSubDataTooBig
	}

	return nil
}

```

### Semantics General Rules


|     Verification     |           Error           | Classification |                              Explanation                              |
| -------------------- | ------------------------- | -------------- | --------------------------------------------------------------------- |
| Signers in committee | ErrSignerNotInCommittee   | Reject         | Signers must belong to validator's or CommitteeID's committee.        |
| Different Domain     | ErrWrongDomain            | Ignore         | MsgID.Domain is different than self domain.                           |
| Invalid Role         | ErrInvalidRole            | Reject         | MsgID.Role is not known.                                              |
| Validator exists     | ErrUnknownValidator       | Ignore         | If MsgID.SenderID is a validator, it must exist.                      |
| Active Validator ID  | ErrValidatorNotAttesting  | Ignore         | If MsgID.SenderID is a validator, it must be active active validator. |
| Validator Liquidated | ErrValidatorLiquidated    | Ignore         | If MsgID.SenderID is a validator, it must not be liquidated.          |
| CommitteeID exists   | ErrNonExistentCommitteeID | Ignore         | If MsgID.SenderID is a committee, it must exist.                      |
| Wrong topic          | ErrIncorrectTopic         | Ignore         | The message should be sent in the correct topic                       |
| Event Message        | ErrEventMessage           | Reject         | MsgType can't be of event message.                                    |
| DKG Message          | ErrDKGMessage             | Reject         | MsgType can't be of DKG message.                                      |
| Unknown MsgType      | ErrUnknownSSVMessageType  | Reject         | MsgType is not known.                                                 |

```go

func (mv *MessageValidation) ValidateSemantics(peerID peer.ID, signedSSVMessage *types.SignedSSVMessage, topic string) error {

	/*
		Messages structures and checks (->)

			type SignedSSVMessage struct {
				Signatures  [][]byte
				OperatorIDs []OperatorID -> Signers are in committee
				SSVMessage  *SSVMessage
				FullData    []byte
			}
			type SSVMessage struct {
				MsgType MsgType -> Can't be event, Can't be DKG, Must be valid (known)
				MsgID   MessageID -> Equal domain, Valid role (known), Validator exists, Active Validator, Validator Liquidated, CommitteeID exists
				Data 	[]byte
			}
	*/

	// Rule: Signers must belong to validator committee or CommitteeID
	for _, signer := range signedSSVMessage.GetOperatorIDs() {
		if !mv.SignerBelongsToCommittee(signer, signedSSVMessage.SSVMessage.MsgID) {
			return ErrSignerNotInCommittee
		}
	}

	// Rule: If domain is different then self domain
	domain := signedSSVMessage.SSVMessage.MsgID.GetDomain()
	if !mv.ValidDomain(domain) {
		return ErrWrongDomain
	}

	// Rule: If role is invalid
	role := signedSSVMessage.SSVMessage.MsgID.GetRoleType()
	if !mv.ValidRole(role) {
		return ErrInvalidRole
	}

	senderID := signedSSVMessage.SSVMessage.MsgID.GetSenderID()
	if role != types.RoleCommittee {
		validatorPK := senderID

		// Rule: Validator does not exist
		if !mv.ExistingValidator(validatorPK) {
			return ErrUnknownValidator
		}

		// Rule: If validator is not active
		if !mv.ActiveValidator(validatorPK) {
			return ErrValidatorNotAttesting
		}

		// Rule: If validator is liquidated
		if mv.ValidatorLiquidated(validatorPK) {
			return ErrValidatorLiquidated
		}
	} else {
		// Rule: Cluster does not exist
		if !mv.ExistingCommitteeID(senderID) {
			return ErrNonExistentCommitteeID
		}
	}

	// Rule: Check if message was sent in the correct topic
	if !mv.CorrectTopic(signedSSVMessage.SSVMessage.MsgID, topic) {
		return ErrIncorrectTopic
	}

	if signedSSVMessage.SSVMessage.MsgType == types.SSVEventMsgType {
		// Rule: Event message
		return ErrEventMessage
	} else if signedSSVMessage.SSVMessage.MsgType == types.DKGMsgType {
		// Rule: DKG message
		return ErrDKGMessage
	} else if signedSSVMessage.SSVMessage.MsgType == types.SSVConsensusMsgType {
		return mv.ValidateConsensusMessageSemantics(peerID, signedSSVMessage)
	} else if signedSSVMessage.SSVMessage.MsgType == types.SSVPartialSignatureMsgType {
		return mv.ValidatePartialSignatureMessageSemantics(peerID, signedSSVMessage)
	} else {
		// Unknown message type
		return ErrUnknownSSVMessageType
	}
}
```

### Consensus

#### Semantics


|           Verification            |              Error               | Classification |                         Explanation                         |
| --------------------------------- | -------------------------------- | -------------- | ----------------------------------------------------------- |
| Non-decided with multiple signers | ErrNonDecidedWithMultipleSigners | Reject         | Non-decided message must have one signer.                   |
| Decided with enough signers       | ErrDecidedNotEnoughSigners       | Reject         | Decided message must have at least a quorum of signers      |
| Prepare or commit with full data  | ErrPrepareOrCommitWithFullData   | Reject         | Prepare or Commit messages must not have FullData.          |
| Invalid full data hash            | ErrInvalidHash                   | Reject         | If there's a FullData field, Message.Root must be the hash. |
| Unknown MsgType                   | ErrUnknownQBFTMessageType        | Reject         | Message.MsgType must be known.                              |
| Zero round                        | ErrZeroRound                     | Reject         | Message.Round must not be zero.                             |
| Mismatched identifier             | ErrMismatchedIdentifier          | Reject         | Message.Identifier must match SSVMessage.Identifier         |


```go

func (mv *MessageValidation) ValidateConsensusMessageSemantics(peerID peer.ID, signedSSVMessage *types.SignedSSVMessage) error {

	/*
		Messages structures and checks (->)

			type SignedSSVMessage struct {
				Signatures  [][]byte
				OperatorIDs []OperatorID -> Valid length for decided
				SSVMessage  *SSVMessage
				FullData    []byte -> Must be empty for prepare and commit (with 1 signer)
			}
			type SSVMessage struct {
				MsgType MsgType
				MsgID   MessageID
				Data 	[]byte
			}
			type Message struct {
				MsgType    				 MessageType -> Valid (known), Must be of type commit for decided message
				Height     				 Height
				Round      				 Round -> Valid (>0)
				Identifier 				 []byte -> Match SSVMessage.MsgID
				Root                     [32]byte -> Must be hash of FullData
				DataRound                Round
				RoundChangeJustification [][]byte
				PrepareJustification     [][]byte
			}
	*/

	// Already verified
	var qbftMessage qbft.Message
	_ = qbftMessage.Decode(signedSSVMessage.SSVMessage.Data)

	signers := signedSSVMessage.GetOperatorIDs()

	if len(signers) > 1 {
		// Rule: Decided msg with different type than Commit
		if qbftMessage.MsgType != qbft.CommitMsgType {
			return ErrNonDecidedWithMultipleSigners
		}

		// Rule: Number of signers must be >= quorum size
		if !mv.ValidSignersLengthForCommitMessage(signers) {
			return ErrDecidedNotEnoughSigners
		}
	}

	if len(signedSSVMessage.FullData) > 0 {
		// Rule: Prepare or commit messages must not have full data
		if (qbftMessage.MsgType == qbft.PrepareMsgType) ||
			(qbftMessage.MsgType == qbft.CommitMsgType && len(signers) == 1) {
			return ErrPrepareOrCommitWithFullData
		}

		// Rule: Full data hash must match root
		if !mv.ValidFullDataRoot(signedSSVMessage.FullData, qbftMessage.Root) {
			return ErrInvalidHash
		}
	}

	// Rule: Consensus message type must be valid
	if !mv.ValidConsensusMessageType(qbftMessage.MsgType) {
		return ErrUnknownQBFTMessageType
	}

	// Rule: Round must not be zero
	if qbftMessage.Round == qbft.NoRound {
		return ErrZeroRound
	}

	// Rule: consensus message must have the same identifier as the ssv message's identifier
	if !mv.MatchedIdentifiers(qbftMessage.Identifier, signedSSVMessage.SSVMessage.MsgID[:]) {
		return ErrMismatchedIdentifier
	}

	return mv.ValidateQBFTLogic(peerID, signedSSVMessage)
}
```

#### QBFT Logic


|              Verification               |                 Error                  | Classification |                              Explanation                               |
| --------------------------------------- | -------------------------------------- | -------------- | ---------------------------------------------------------------------- |
| Not Leader                              | ErrSignerNotLeader                     | Reject         | Signer is not leader for round.                                        |
| Different decided with same signers     | ErrDecidedWithSameSigners              | Ignore         | Signer already sent different decided for duty with the same signers.  |
| Double Proposal with different FullData | ErrDuplicatedProposalWithDifferentData | Reject         | Signer already sent a different proposal for round.                    |
| Double Proposal                         | ErrDuplicatedMessage                   | Reject         | Signer already sent a proposal for round.                              |
| Double Prepare                          | ErrDuplicatedMessage                   | Reject         | Signer already sent a Prepare for round.                               |
| Double Commit                           | ErrDuplicatedMessage                   | Reject         | Signer already sent a Commit for round.                                |
| Double Round-Change                     | ErrDuplicatedMessage                   | Reject         | Signer already sent a Round-Change for round.                          |
| Round in round-spread                   | ErrEstimatedRoundNotInAllowedSpread             | Ignore         | Message must be in time for round with an allowed spread of 1 round.   |
| Already advanced round                  | ErrRoundAlreadyAdvanced                | Ignore         | Signer is already in a future round.                                   |
| Unexpected Round-Change justification   | ErrUnexpectedRoundChangeJustifications | Reject         | Round-Change justification can only be for a Proposal or Round-Change. |
| Unexpected prepare justification        | ErrUnexpectedPrepareJustifications     | Reject         | Preapre justification can only be for Proposal.                        |

```go

func (mv *MessageValidation) ValidateQBFTLogic(peerID peer.ID, signedSSVMessage *types.SignedSSVMessage) error {

	/*
		Messages structures and checks (->)

			type SignedSSVMessage struct {
				Signatures  [][]byte
				OperatorIDs []OperatorID -> Must be leader if message is Proposal, Decided msg can't have the same signers as previously sent before for the same duty
				SSVMessage  *SSVMessage
				FullData    []byte
			}
			type SSVMessage struct {
				MsgType MsgType
				MsgID   MessageID
				Data 	[]byte
			}
			type Message struct {
				MsgType    				 MessageType -> Can't send two proposals with different data, Message count rules
				Height     				 Height
				Round      				 Round -> Must belong to round spread, Already advanced to later round
				Identifier 				 []byte
				Root                     [32]byte
				DataRound                Round
				RoundChangeJustification [][]byte -> Can only exist for Proposal or Round-Change messages
				PrepareJustification     [][]byte -> Can only exist for Proposal messages
			}
	*/

	// Already verified
	var qbftMessage qbft.Message
	_ = qbftMessage.Decode(signedSSVMessage.SSVMessage.Data)

	peerState, err := mv.GetPeerState(peerID, signedSSVMessage.SSVMessage.MsgID, qbftMessage.Height)
	if err != nil {
		return err
	}

	signers := signedSSVMessage.GetOperatorIDs()

	if qbftMessage.MsgType == qbft.ProposalMsgType {
		// Rule: Signer must be the leader
		if !mv.IsLeader(signers[0], qbftMessage.Height, qbftMessage.Round) {
			return ErrSignerNotLeader
		}
	}

	if len(signers) > 1 {
		// Rule: Decided msg can't have the same signers as previously sent before for the same duty
		if mv.HasSentSameDecidedSigners(peerID, signedSSVMessage.OperatorIDs, signedSSVMessage.SSVMessage.MsgID, qbftMessage.Height) {
			return ErrDecidedWithSameSigners
		}
	}

	if len(signers) == 1 {

		if consensusMessage.Round == peerState.Round {
		    // Rule: Peer must not send two proposals with different data
			if mv.PeerHasSentProposalWithDifferentData(peerID, qbftMessage.MsgType, signedSSVMessage.SSVMessage.MsgID, qbftMessage.Height, qbftMessage.Round, signedSSVMessage.FullData) {
				return ErrDuplicatedProposalWithDifferentData
			}

		    // Rule: Peer must send only 1 proposal, 1 prepare, 1 commit and 1 round-change per round
		    if !mv.ValidConsensusMessageCount(peerID, signedSSVMessage.SSVMessage.MsgID, qbftMessage.Height, qbftMessage.MsgType, qbftMessage.Round) {
				return ErrDuplicatedMessage
		    }
		}

		// Rule: Round must not be smaller then current peer's round -1 or +1. Only for non-decided messages
		if !mv.RoundBelongToAllowedSpread(peerID, qbftMessage.Round, signedSSVMessage.SSVMessage.MsgID) {
			return ErrEstimatedRoundNotInAllowedSpread
		}

		// Rule: Ignore if peer already advanced to a later round. Only for non-decided messages
		if mv.PeerAlreadyAdvancedRound(peerID, signedSSVMessage.SSVMessage.MsgID, qbftMessage.Height, qbftMessage.Round) {
			return ErrRoundAlreadyAdvanced
		}
	}

    // Rule: Can only exist for Proposal or Round-Change messages
    if !mv.ValidRoundChangeJustificationForMessageType(qbftMessage) {
		return ErrUnexpectedRoundChangeJustifications
    }

    // Rule: Can only exist for Proposal messages
    if !mv.ValidPrepareJustificationForMessageType(qbftMessage) {
		return ErrUnexpectedPrepareJustifications
    }

	return mv.ValidateQBFTMessageByDutyLogic(peerID, signedSSVMessage)
}
```

#### Duty Logic

|       Verification        |             Error             | Classification |                                                                                             Explanation                                                                                              |
| ------------------------- | ----------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Already advanced slot     | ErrSlotAlreadyAdvanced        | Ignore         | (Non-committee roles) Signer already advanced to later slot.                                                                                                                                         |
| Invalid role for consensus  | ErrUnexpectedConsensusMessage | Reject         | SSVMessage.MsgID.Role must not be ValidatorRegistration or VoluntaryExit.                                                                                                                            |
| No beacon duty            | ErrNoDuty                     | Ignore         | If Proposal or Sync committee contribution duty, check if duty exists with beacon node.                                                                                                              |
| Slot not in time for role | ErrEarlySlotMessage or ErrLateSlotMessage              | Ignore         | Must arrive from `slot_start(Height) - ClockErrorTolerance - EarlyMessageMargin` to `slot_start(Height + TTL) + LateMessageMargin + ClockErrorTolerance`,<br> with a TTL of 34 slots (committee and aggregator) or 3 (else). |
| Too many duties per epoch | ErrTooManyDutiesPerEpoch      | Ignore         | If role is either aggregator, voluntary exit and validator registration,<br> it's allowed 2 duties per epoch. Else if committee,<br> 2*V (if no validator is doing sync committee).<br> Else accept. |
| Valid round for role      | ErrRoundTooHigh               | Ignore         | For committee and aggregation, round can go up to 12. For the proposer, it can go up to 2. Else, it can go up to 6.<br> Ignored, as older nodes still send and relay proposer rounds 3 to 6.         |


```go

func (mv *MessageValidation) ValidateQBFTMessageByDutyLogic(peerID peer.ID, signedSSVMessage *types.SignedSSVMessage) error {

	/*
		Messages structures and checks (->)

			type SignedSSVMessage struct {
				Signatures  [][]byte
				OperatorIDs []OperatorID
				SSVMessage  *SSVMessage
				FullData    []byte
			}
			type SSVMessage struct {
				MsgType MsgType
				MsgID   MessageID -> Role must have consensus, Must be assigned to duty if role is Proposal or Sync Committee Aggregator
				Data 	[]byte
			}
			type Message struct {
				MsgType    				 MessageType
				Height     				 Height -> Must belong to spread for role, Satisfies a maximum number of duties per epoch for role, Must not be "old"
				Round      				 Round -> Must be below cut-off for role
				Identifier 				 []byte
				Root                     [32]byte
				DataRound                Round
				RoundChangeJustification [][]byte
				PrepareJustification     [][]byte
			}
	*/

	// Already verified
	var qbftMessage qbft.Message
	_ = qbftMessage.Decode(signedSSVMessage.SSVMessage.Data)

	// Rule: Height must not be "old". I.e., signer must not have already advanced to a later slot.
	if signedSSVMessage.SSVMessage.MsgID.GetRoleType() != types.RoleCommittee { // Rule only for validator runners
		if !mv.MessageFromOldSlot(peerID, signedSSVMessage.SSVMessage.MsgID, qbftMessage.Height) {
			return ErrSlotAlreadyAdvanced
		}
	}

	// Rule: Duty role has consensus (true except for ValidatorRegistration and VoluntaryExit)
	if !mv.ValidRoleForConsensus(signedSSVMessage.SSVMessage.MsgID.GetRoleType()) {
		return ErrUnexpectedConsensusMessage
	}

    // Rule: For proposal and sync committee aggregation duties, we check if the validator is assigned to it
    if err := mv.ValidBeaconDuty(signedSSVMessage.SSVMessage.MsgID.GetSenderID(), signedSSVMessage.SSVMessage.MsgID.GetRoleType(), phase0.Slot(qbftMessage.Height)); err != nil {
		return err
    }

	// Rule: current slot(height) must be between duty's starting slot and:
	// - duty's starting slot + 34 (committee and aggregation)
	// - duty's starting slot + 3 (other types)
	if err := mv.ValidDutySlot(peerID, phase0.Slot(qbftMessage.Height), signedSSVMessage.SSVMessage.MsgID.GetRoleType()); err != nil {
		// Err should be ErrEarlySlotMessage or ErrLateSlotMessage
		return err
	}

	// Rule: valid number of duties per epoch:
	// - 2 for aggregation, voluntary exit and validator registration
	// - 2*V for Committee duty (where V is the number of validators in the cluster) (if no validator is doing sync committee in this epoch)
	// - else, accept
	if !mv.ValidNumberOfDutiesPerEpoch(peerID, signedSSVMessage.SSVMessage.MsgID, phase0.Slot(qbftMessage.Height)) {
		return ErrTooManyDutiesPerEpoch
	}

	// Rule: Round cut-offs for roles:
	// - 12 (committee and aggregation)
	// - 2 (proposer)
	// - 6 (other types)
	if !mv.ValidRoundForRole(qbftMessage.Round, signedSSVMessage.SSVMessage.MsgID.GetRoleType()) {
		return ErrRoundTooHigh
	}

	return nil
}

func (mv *MessageValidation) ValidBeaconDuty() error {

	// Rule: For a proposal duty message, we check if the validator is assigned to it
	if signedSSVMessage.SSVMessage.MsgID.GetRoleType() == types.RoleProposer {
		if !mv.HasProposerDuty(signedSSVMessage.SSVMessage.MsgID.GetSenderID(), phase0.Slot(qbftMessage.Height)) {
			return ErrNoDuty
		}
	}

	// Rule: For a sync committee aggregation duty message, we check if the validator is assigned to it
	if signedSSVMessage.SSVMessage.MsgID.GetRoleType() == types.RoleSyncCommitteeContribution {
		if !mv.HasSyncCommitteeDuty(signedSSVMessage.SSVMessage.MsgID.GetSenderID(), phase0.Slot(qbftMessage.Height)) {
			return ErrNoDuty
		}
	}

    return nil
}

```

### Partial Signatures

#### Semantics

|        Verification        |                Error                | Classification | Explanation |
| -------------------------- | ----------------------------------- | -------------- | ----------- |
| More than one signer       | ErrPartialSigOneSigner              | Reject         | Must have only 1 signer.            |
| Unexpected FullData         | ErrFullDataNotInConsensusMessage    | Reject         | Must not have FullData.            |
| Unknown type               | ErrInvalidPartialSignatureType      | Reject         | Type not known.            |
| Wrong type for role        | ErrPartialSignatureTypeRoleMismatch | Reject         | Type must match role:<br> PostConsensusPartialSig for Committee,<br> RandaoPartialSig or PostConsensusPartialSig for Proposer,<br> SelectionProofPartialSig or PostConsensusPartialSig for Aggregator,<br> SelectionProofPartialSig or PostConsensusPartialSig for Sync committee contribution,<br> ValidatorRegistrationPartialSig for Validator Registration,<br> VoluntaryExitPartialSig for Voluntary Exit |
| No PartialSignatureMessage                 | ErrNoPartialSignatureMessages | Reject | Message must have at least one PartialSignatureMessage. |
| Wrong BLS Signature Size                   | ErrWrongBLSSignatureSize      | Reject | $\forall i$ PartialSignatureMessages.Message[i].Signature must have the correct length. |
| Inconsistent signer                        | ErrInconsistentSigners        | Reject | $\forall i$ PartialSignatureMessages.Message[i].Signer must be the same as the<br> SignedSSVMessage.OperatorIDs[0]. |
| Validator's index mismatch                 | ErrValidatorIndexMismatch     | Ignore | $\forall i$ PartialSignatureMessages.Message[i].ValidatorIndex must belong to SSVMessage.SenderID().<br> Checked once every other rule has passed for all entries, since only this one depends on the receiver's view of the registry. |

```go

func (mv *MessageValidation) ValidatePartialSignatureMessageSemantics(peerID peer.ID, signedSSVMessage *types.SignedSSVMessage) error {

	/*
		Messages structures and checks (->)

			type SignedSSVMessage struct {
				Signatures  [][]byte
				OperatorIDs []OperatorID -> Must have len = 1
				SSVMessage  *SSVMessage
				FullData    []byte -> Must be empty
			}
			type SSVMessage struct {
				MsgType MsgType
				MsgID   MessageID
				Data 	[]byte
			}
			type PartialSignatureMessages struct {
				Type     PartialSigMsgType -> Valid, Aligned to MsgID.Role
				Slot     phase0.Slot -> MsgID.Role must exist at the slot's fork
				Messages []*PartialSignatureMessage -> Must not be empty, Valid number of signatures (roles other than committee and sync committee contribution)
			}

			type PartialSignatureMessage struct {
				PartialSignature Signature -> Correct size
				SigningRoot      [32]byte
				Signer         	 OperatorID -> Consistent with SignedSSVMessage.OperatorIDs[0]
				ValidatorIndex 	 phase0.ValidatorIndex -> Same in every entry (validator roles), Must belong to MsgID.Committee or Validator
			}
	*/

	// Already verified
	var partialSignatureMessages types.PartialSignatureMessages
	_ = partialSignatureMessages.Decode(signedSSVMessage.SSVMessage.Data)

	// Rule: Partial Signature message must have 1 signer
	signers := signedSSVMessage.GetOperatorIDs()
	if len(signers) != 1 {
		return ErrPartialSigOneSigner
	}
	signer := signers[0]

	// Rule: Partial signature message must not have full data
	if len(signedSSVMessage.FullData) > 0 {
		return ErrFullDataNotInConsensusMessage
	}

	// Rule: Valid signature type
	if !mv.ValidPartialSignatureType(partialSignatureMessages.Type) {
		return ErrInvalidPartialSignatureType
	}

	// Rule: Partial signature type must match expected type:
	// - PostConsensusPartialSig, for Committee duty
	// - RandaoPartialSig or PostConsensusPartialSig for Proposer
	// - SelectionProofPartialSig or PostConsensusPartialSig for Aggregator
	// - SelectionProofPartialSig or PostConsensusPartialSig for Sync committee contribution
	// - ValidatorRegistrationPartialSig for Validator Registration
	// - VoluntaryExitPartialSig for Voluntary Exit
	if !mv.ExpectedPartialSignatureTypeForRole(partialSignatureMessages.Type, signedSSVMessage.SSVMessage.MsgID) {
		return ErrPartialSignatureTypeRoleMismatch
	}

	// Rule: Partial signature message must have at least one signature
	if len(partialSignatureMessages.Messages) == 0 {
		return ErrNoPartialSignatureMessages
	}

	// Rules from the Gloas fork section
	if err := mv.ValidateGloasPartialSignatureSemantics(signedSSVMessage, &partialSignatureMessages); err != nil {
		return err
	}

	for _, psigMsg := range partialSignatureMessages.Messages {
		// Rule: Partial signature must have expected length
		if len(psigMsg.PartialSignature) != PartialSignatureSize {
			return ErrWrongBLSSignatureSize
		}
		// Rule: Partial signature signer must be consistent
		if psigMsg.Signer != signer {
			return ErrInconsistentSigners
		}
	}

	// Rule: Validator index must match with validatorPK or one of CommitteeID's validators. Checked after the rules
	// that read only the packet, so a malformed packet gets the same verdict whatever its entry order.
	for _, psigMsg := range partialSignatureMessages.Messages {
		if !mv.ValidatorIndexBelongsToCommittee(psigMsg.ValidatorIndex, signedSSVMessage.SSVMessage.MsgID) {
			return ErrValidatorIndexMismatch
		}
	}

	return mv.ValidatePartialSigMessagesByDutyLogic(peerID, signedSSVMessage)
}
```

#### Duty Logic

|         Verification         |          Error           | Classification |                                                                                             Explanation                                                                                              |
| ---------------------------- | ------------------------ | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Already advanced slot        | ErrSlotAlreadyAdvanced   | Ignore         | (Non-committee roles) Signer already advanced to later slot.                                                                                                                                         |
| No beacon duty               | ErrNoDuty                | Ignore         | If Proposal or Sync committee contribution duty, check if duty exists with beacon node.                                                                                                              |
| Invalid signature type count | ErrInvalidPartialSignatureTypeCount or ErrPartialSignatureAlreadyReceived | Reject or Ignore | It allows only:<br> 1 PostConsensusPartialSig, for Committee duty,<br> 1 RandaoPartialSig and 1 PostConsensusPartialSig for Proposer,<br> 1 SelectionProofPartialSig and 1 PostConsensusPartialSig for Aggregator,<br> 1 SelectionProofPartialSig and 1 PostConsensusPartialSig for Sync committee contribution,<br> 1 ValidatorRegistrationPartialSig for Validator Registration,<br> 1 VoluntaryExitPartialSig for Voluntary Exit.<br> Only a repeat from the peer that delivered the first copy is rejected. One relayed by a different peer is ignored, as that peer can't know the first copy already reached us. |
| Slot not in time for role    | ErrEarlySlotMessage or ErrLateSlotMessage         | Ignore         | Must arrive from `slot_start(Slot) - ClockErrorTolerance - EarlyMessageMargin` to `slot_start(Slot + TTL) + LateMessageMargin + ClockErrorTolerance`,<br> with a TTL of 34 slots (committee and aggregator) or 3 (else).<br> Validator registration and voluntary exit have no lateness bound. |
| Too many duties per epoch    | ErrTooManyDutiesPerEpoch | Ignore         | If role is either aggregator, voluntary exit and validator registration,<br> it's allowed 2 duties per epoch. Else if committee,<br> 2*V (if no validator is doing sync committee).<br> Else accept. |
| Too many partial signatures  | ErrTooManyPartialSignatureMessages                | Reject         | For the committee role, it's allowed $min(2*V, V + $ SYNC_COMMITTEE_SIZE $)$ <br> where $V$ is the number of committee's validators.<br> For sync committee contribution, it's allowed 13.<br> Else, only 1.  |
| Triple validator index       | ErrTripleValidatorIndexInPartialSignatures                | Reject         | For the committee role, a validator index can't be associated with more than 2 signatures. |


```go

func (mv *MessageValidation) ValidatePartialSigMessagesByDutyLogic(peerID peer.ID, signedSSVMessage *types.SignedSSVMessage) error {

	/*
		Messages structures and checks (->)

			type SignedSSVMessage struct {
				Signatures  [][]byte
				OperatorIDs []OperatorID
				SSVMessage  *SSVMessage
				FullData    []byte
			}
			type SSVMessage struct {
				MsgType MsgType
				MsgID   MessageID -> Must be assigned to duty if role is Proposal or Sync Committee Aggregator
				Data 	[]byte
			}
			type PartialSignatureMessages struct {
				Type     PartialSigMsgType -> Message count rules
				Slot     phase0.Slot -> Must belong to allowed spread, Satisfies a maximum number of duties per epoch for role, Must not be "old"
				Messages []*PartialSignatureMessage -> Valid number of signatures (committee duty and sync committee contribution)
			}

			type PartialSignatureMessage struct {
				PartialSignature Signature
				SigningRoot      [32]byte
				Signer         	 OperatorID
				ValidatorIndex 	 phase0.ValidatorIndex -> Can't appear more than 2 times for role Committee
			}
	*/

	// Already verified
	var partialSignatureMessages types.PartialSignatureMessages
	_ = partialSignatureMessages.Decode(signedSSVMessage.SSVMessage.Data)


	// Rule: Height must not be "old". I.e., signer must not have already advanced to a later slot.
	if signedSSVMessage.SSVMessage.MsgID.GetRoleType() != types.RoleCommittee { // Rule only for validator runners
		if !mv.MessageFromOldSlot(peerID, signedSSVMessage.SSVMessage.MsgID, partialSignatureMessages.Slot) {
			return ErrSlotAlreadyAdvanced
		}
	}


    // Rule: For proposal and sync committee aggregation duties, we check if the validator is assigned to it
    if err := mv.ValidBeaconDuty(signedSSVMessage.SSVMessage.MsgID.GetSenderID(), signedSSVMessage.SSVMessage.MsgID.GetRoleType(), partialSignatureMessages.Slot); err != nil {
		return err
    }

	// Rules from the Gloas fork section
	if err := mv.ValidateGloasPartialSigDutyLogic(signedSSVMessage, &partialSignatureMessages); err != nil {
		return err
	}

	// Rule: peer must send only:
	// - 1 PostConsensusPartialSig, for Committee duty
	// - 1 RandaoPartialSig and 1 PostConsensusPartialSig for Proposer
	// - 1 SelectionProofPartialSig and 1 PostConsensusPartialSig for Aggregator
	// - 1 SelectionProofPartialSig and 1 PostConsensusPartialSig for Sync committee contribution
	// - 1 ValidatorRegistrationPartialSig for Validator Registration
	// - 1 VoluntaryExitPartialSig for Voluntary Exit
	if err := mv.ValidPartialSigMessageCount(peerID, signedSSVMessage.SSVMessage.MsgID, &partialSignatureMessages); err != nil {
		// Err should be ErrInvalidPartialSignatureTypeCount, or ErrPartialSignatureAlreadyReceived if a different peer
		// delivered the first copy
		return err
	}

	// Rule: current slot must be between duty's starting slot and:
	// - duty's starting slot + 34 (committee and aggregation)
	// - duty's starting slot + 3 (other duties)
	// - no bound (validator registration and voluntary exit)
	if err := mv.ValidDutySlot(peerID, partialSignatureMessages.Slot, signedSSVMessage.SSVMessage.MsgID.GetRoleType()); err != nil {
		// Err should be ErrEarlySlotMessage or ErrLateSlotMessage
		return err
	}

	// Rule: valid number of duties per epoch:
	// - 2 for aggregation, voluntary exit and validator registration
	// - 2*V for Committee duty (where V is the number of validators in the cluster) (if no validator is doing sync committee in this epoch)
	// - else, accept
	if !mv.ValidNumberOfDutiesPerEpoch(peerID, signedSSVMessage.SSVMessage.MsgID, partialSignatureMessages.Slot) {
		return ErrTooManyDutiesPerEpoch
	}

	if signedSSVMessage.SSVMessage.MsgID.GetRoleType() == types.RoleCommittee {

		// Rule: The number of signatures must be <= min(2*V, V + SYNC_COMMITTEE_SIZE) where V is the number of validators assigned to the cluster
		if !mv.ValidNumberOfSignaturesForCommitteeDuty(signedSSVMessage.SSVMessage.MsgID.GetSenderID(), &partialSignatureMessages) {
			return ErrTooManyPartialSignatureMessages
		}

		// Rule: a ValidatorIndex can't appear more than 2 times in the []*PartialSignatureMessage list
		if !mv.NoTripleValidatorOccurrence(&partialSignatureMessages) {
			return ErrTripleValidatorIndexInPartialSignatures
		}
	} else if signedSSVMessage.SSVMessage.MsgID.GetRoleType() == types.RoleSyncCommitteeContribution {
		// Rule: The number of signatures must be <= MaxSignaturesInSyncCommitteeContribution for the sync comittee contribution duty
		if len(partialSignatureMessages.Messages) > MaxSignaturesInSyncCommitteeContribution {
			return ErrTooManyPartialSignatureMessages
		}
	}
	// The other roles' number of signatures is checked in ValidateGloasPartialSignatureSemantics.

	return nil
}
```

### Gloas fork (ePBS)

From `GLOAS_FORK_EPOCH`, the Gloas fork ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732), SSV's [SIP-94](https://github.com/ssvlabs/SIPs/pull/94)) makes these changes:
- it adds two validator-scoped duties: payload timeliness committee (PTC) attestation, and proposer preferences;
- the proposer's post-consensus packet also carries the execution-payload envelope's signature;
- validator registration is deprecated;
- the beacon deadlines move earlier in the slot, and so do the QBFT round timers anchored to them ([SIP-105](https://github.com/ssvlabs/SIPs/pull/105)).

This section lists the rules the fork adds or modifies, following SIP-94 §7 and SIP-105. Every rule above still applies unless a row here modifies it. Message validation stays content-agnostic: it checks structure and metadata, never beacon-object content.

#### Activation

Every node must run these rules before epoch `GLOAS_FORK_EPOCH - MIN_SEED_LOOKAHEAD`: in the `MIN_SEED_LOOKAHEAD` epochs before the fork, operators already send proposer preferences and request auths for proposal slots in the first Gloas epoch (SIP-94 §5). A node still on the rules above rejects role 8 and partial signature type 9 as unknown, which lowers the score of every upgraded peer that sends or forwards them. Likewise, nodes must accept the two-entry proposer packet and multi-entry RequestAuthPartialSig packets before any operator sends them (the SIP-94 §4 and §5 deployment notes).

Every fork check here keys on the message's slot, not on the receiver's epoch. The one exception is Registration after the fork, which reads the receiver's clock.

#### New roles and partial signature types

|         Role (wire value)         | Consensus messages |                        Partial signature types                        |       Message slot       |
| --------------------------------- | ------------------ | --------------------------------------------------------------------- | ------------------------ |
| `RolePTCAttester` (7)             | Rejected           | `PTCAttesterPartialSig` (7)                                           | The PTC attestation slot |
| `RoleProposerPreferences` (8)     | Rejected           | `ProposerPreferencesPartialSig` (8), `RequestAuthPartialSig` (9)      | The proposal slot        |

Both roles are validator-scoped, like validator registration and voluntary exit: `MsgID` carries the validator public key, and messages use the cluster's existing topic.

A validator's preferences are emitted ahead of its proposal slot, anywhere in the proposer lookahead: the current epoch and the `MIN_SEED_LOOKAHEAD` epochs after it. `RequestAuthPartialSig` carries the builder request-auth round, which rides the same duty.

#### Consensus: QBFT Logic

|           Verification           |                Error                | Classification | Explanation |
| -------------------------------- | ----------------------------------- | -------------- | ----------- |
| Round in round-spread (modified) | ErrEstimatedRoundNotInAllowedSpread | Ignore         | A non-decided message of the committee, aggregator or sync committee contribution role must have `max(1, estimated - 2) <= Round <= estimated + 1`, where `estimated` is SIP-105's `estimatedRound(role, Height, receivedAt - slot_start(Height))`. The head start it uses depends on the fork at slot `Height`: one interval for committee and two for the other two roles, where an interval is a quarter of the slot at Gloas slots and a third before (3s and 6s, against 4s and 8s, on mainnet). The proposer is exempt: it times its rounds from its instance start, which validation can't see. |

#### Consensus: Duty Logic

|             Verification              |             Error             | Classification |                                            Explanation                                             |
| ------------------------------------- | ----------------------------- | -------------- | -------------------------------------------------------------------------------------------------- |
| Invalid role for consensus (modified) | ErrUnexpectedConsensusMessage | Reject         | SSVMessage.MsgID.Role must also not be PTCAttester or ProposerPreferences: neither duty runs QBFT. |

#### Partial Signatures: Semantics

|                    Verification                     |                Error                | Classification | Explanation |
| --------------------------------------------------- | ----------------------------------- | -------------- | ----------- |
| Role before the fork (new)                          | ErrInvalidRole                      | Reject         | PTCAttester and ProposerPreferences messages must have `epoch(Slot) >= GLOAS_FORK_EPOCH`. The preferences emitted before the fork carry post-fork proposal slots, so they pass. |
| Registration at a Gloas slot (new)                  | ErrInvalidRole                      | Reject         | ValidatorRegistration messages must have `epoch(Slot) < GLOAS_FORK_EPOCH`. Honest registrations always carry pre-fork slots. |
| Unknown type (modified)                             | ErrInvalidPartialSignatureType      | Reject         | PTCAttesterPartialSig, ProposerPreferencesPartialSig and RequestAuthPartialSig become known types. |
| Wrong type for role (modified)                      | ErrPartialSignatureTypeRoleMismatch | Reject         | Adds:<br> PTCAttesterPartialSig for PTCAttester,<br> ProposerPreferencesPartialSig or RequestAuthPartialSig for ProposerPreferences. |
| Too many signatures for a validator role (modified) | ErrTooManyPartialSignatureMessages  | Reject         | For validator roles other than sync committee contribution, a packet carries one PartialSignatureMessage, except:<br> 1 to 8 for RequestAuthPartialSig,<br> up to 2 for a Proposer PostConsensusPartialSig at a Gloas slot (the block root and, on the self-build path, the execution-payload envelope root).<br> This replaces the "Else, only 1" clause of the duty-logic Too many partial signatures row: checking the count here rejects an over-long packet before a duty-logic budget can ignore it. Which roots the entries carry is checked by the duty runner, not here. |
| Inconsistent validator index (new)                  | ErrInconsistentValidatorIndex       | Reject         | For every validator role, at every slot, $\forall i$ PartialSignatureMessages.Message[i].ValidatorIndex must be the same. It runs over all entries before Validator's index mismatch, so a mixed packet is rejected whatever its entry order. Reject is safe here, as this check reads only the packet. |

#### Partial Signatures: Duty Logic

|              Verification               |                                   Error                                   |  Classification  | Explanation |
| --------------------------------------- | ------------------------------------------------------------------------- | ---------------- | ----------- |
| Registration after the fork (new)       | ErrValidatorRegistrationRetired                                           | Ignore           | ValidatorRegistration messages are ignored once the local wall-clock epoch is past `GLOAS_FORK_EPOCH`, whatever their slot. Registrations have no slot deadline, so one stamped with a pre-fork slot but arriving after the fork can only be a replay. The fork epoch itself still admits partials in flight from the last pre-fork slots. The rule ignores rather than rejects, because it depends on the receiver's clock, not on the message. |
| Already advanced slot (modified)        | ErrSlotAlreadyAdvanced                                                    | Ignore           | ProposerPreferences is exempt: a signer holds its whole lookahead at once, so a lower-slot message is a concurrent duty, not a stale one. Its lateness deadline bounds it instead. |
| No beacon duty (modified)               | ErrNoDuty                                                                 | Ignore           | Adds:<br> for PTCAttester, the validator must hold a PTC assignment at `Slot`,<br> for ProposerPreferences, the validator must hold a proposer assignment at `Slot` (the proposal slot).<br> Like every duty-assignment check, both apply only once the node holds a fresh view of the duties for the slot's epoch (see [duty views](#duty-views)). |
| Invalid signature type count (modified) | ErrInvalidPartialSignatureTypeCount or ErrPartialSignatureAlreadyReceived | Reject or Ignore | Adds 1 PTCAttesterPartialSig for PTCAttester. As for every type, only the same peer's repeat is rejected. ProposerPreferencesPartialSig and RequestAuthPartialSig are budgeted by distinct signing root instead (next two rows). |
| Preference root budget (new)            | ErrSigningRootNotNew or ErrSigningRootBudgetExceeded                      | Ignore           | ProposerPreferencesPartialSig allows up to 4 distinct signing roots per (`MsgID`, signer, `Slot`), so that a preference can be re-emitted when its inputs change, e.g. after a `dependent_root` reorg. A message is ignored when its root was already recorded, whichever peer relays it, or when its root is new but 4 are already recorded. The root is recorded only when the message is accepted. |
| Request-auth root budget (new)          | ErrSigningRootNotNew or ErrSigningRootBudgetExceeded                      | Ignore           | RequestAuthPartialSig allows up to 8 distinct signing roots per (`MsgID`, signer, `Slot`), and a root repeated within one packet counts once. A packet is ignored when it adds no new root, or when the recorded roots plus its new roots exceed 8. A packet that mixes recorded and new roots is accepted, and all of its new roots are recorded together. The two budgets are tracked separately. |
| Slot not in time for role (modified)    | ErrEarlySlotMessage or ErrLateSlotMessage                                 | Ignore           | PTCAttester has a TTL of 3 slots.<br> ProposerPreferences must arrive from `epoch_start(epoch(Slot) - MIN_SEED_LOOKAHEAD) - ClockErrorTolerance - EarlyMessageMargin`, as the proposer becomes known at that epoch's start, to `slot_start(Slot + 2) + LateMessageMargin + ClockErrorTolerance`. |
| Too many duties per epoch (modified)    | ErrTooManyDutiesPerEpoch                                                  | Ignore           | PTCAttester: 2 per epoch (a validator sits on one beacon committee per epoch, plus a reorg margin).<br> ProposerPreferences: `SLOTS_PER_EPOCH` per epoch (at most one proposal per slot).<br> Both count distinct duty slots per (`MsgID`, signer, epoch of `Slot`), recorded only when a message is accepted. RequestAuthPartialSig rides the preference duty's slots and adds none. |

#### Duty views

Every duty-assignment check (No beacon duty) applies only once the node has fetched the duties for the epoch of the message's slot. A not-yet-fetched epoch is tolerated rather than ignored, since the message can legitimately arrive first.

A view fetched before the node's latest validator-set change is treated as not yet fetched, and so is one fetched before its latest detected `dependent_root` change for that epoch. The check stays skipped until a refresh completed after the change is installed. Duty-checked roles broadcast one-shot partials, such as a proposer's RANDAO partial: gossip's seen-cache suppresses an identical re-broadcast, so a wrongly ignored first copy can starve a short-lived duty.

The ssv node applies this tolerance only to PTCAttester and ProposerPreferences, and to RANDAO partials in an epoch's first slot. Its other duty-assignment checks are still strict.

#### State retention

The state behind these rules (recorded signing roots, duty counts) must be kept while any message it gates is still acceptable. For a message slot `S`, that is from `S`'s earliest acceptable arrival through its lateness deadline, with the edges of Slot not in time for role.

For ProposerPreferences, that window runs from `epoch_start(epoch(S) - MIN_SEED_LOOKAHEAD) - ClockErrorTolerance - EarlyMessageMargin` to `slot_start(S + 2) + LateMessageMargin + ClockErrorTolerance`. Acceptable slots then span up to three consecutive epochs, so duty counts must be kept for each of them.

Evicting live state early re-opens the budgets above: a recorded root would be accepted and forwarded again as a new one.

#### Code

```go

// This section modifies these existing functions:
// - ValidRole: RolePTCAttester and RoleProposerPreferences are known roles.
// - RoundBelongToAllowedSpread: takes Height and receivedAt instead of peerID. It computes SIP-105's estimatedRound
//   with the head start of Height's fork, accepts max(1, estimated - 2) <= Round <= estimated + 1, and skips the
//   proposer.
// - ValidRoleForConsensus: false for RolePTCAttester and RoleProposerPreferences.
// - ValidPartialSignatureType: PTCAttesterPartialSig, ProposerPreferencesPartialSig and RequestAuthPartialSig are
//   known types.
// - ExpectedPartialSignatureTypeForRole: PTCAttesterPartialSig for RolePTCAttester, ProposerPreferencesPartialSig or
//   RequestAuthPartialSig for RoleProposerPreferences.
// - MessageFromOldSlot: RoleProposerPreferences is exempt.
// - ValidBeaconDuty: checks only once FreshDutiesKnown, like the duty checks in ValidateGloasPartialSigDutyLogic.
// - ValidPartialSigMessageCount: 1 PTCAttesterPartialSig for RolePTCAttester. ProposerPreferencesPartialSig and
//   RequestAuthPartialSig are budgeted by ValidDistinctRootBudget instead.
// - ValidDutySlot: a TTL of 3 slots for RolePTCAttester. RoleProposerPreferences must arrive from
//   epoch_start(epoch(Slot) - MinSeedLookahead) - ClockErrorTolerance - EarlyMessageMargin to
//   slot_start(Slot + 2) + LateMessageMargin + ClockErrorTolerance.
// - ValidNumberOfDutiesPerEpoch: 2 for RolePTCAttester and SLOTS_PER_EPOCH for RoleProposerPreferences, counting
//   distinct duty slots per (MsgID, signer, epoch of Slot).

const (
	MinSeedLookahead                    = 1 // MIN_SEED_LOOKAHEAD
	MaxRequestAuthEntries               = 8 // entries per RequestAuthPartialSig packet
	MaxProposerPreferencesDistinctRoots = 4 // per (MsgID, signer, Slot)
	MaxRequestAuthDistinctRoots         = 8 // per (MsgID, signer, Slot)
)

var (
	ErrInconsistentValidatorIndex   = Error{text: "validator index differs across partial signatures", reject: true}
	ErrSigningRootNotNew            = Error{text: "partial signature adds no new signing root"}
	ErrSigningRootBudgetExceeded    = Error{text: "signer's distinct signing-root budget for the slot is spent"}
	ErrValidatorRegistrationRetired = Error{text: "validator registrations ended with the Gloas fork"}
)

// ValidateGloasPartialSignatureSemantics holds this section's rules for ValidatePartialSignatureMessageSemantics,
// which calls it before its per-entry rules.
func (mv *MessageValidation) ValidateGloasPartialSignatureSemantics(signedSSVMessage *types.SignedSSVMessage, partialSignatureMessages *types.PartialSignatureMessages) error {
	role := signedSSVMessage.SSVMessage.MsgID.GetRoleType()
	isGloas := mv.IsGloasAtSlot(partialSignatureMessages.Slot)

	// Rule: PTC attestation and proposer preferences do not exist before the fork
	if (role == types.RolePTCAttester || role == types.RoleProposerPreferences) && !isGloas {
		return ErrInvalidRole
	}

	// Rule: validator registration is deprecated at the fork
	if role == types.RoleValidatorRegistration && isGloas {
		return ErrInvalidRole
	}

	if role == types.RoleCommittee {
		return nil
	}

	if role != types.RoleSyncCommitteeContribution {
		// Rule: a validator-role packet carries one PartialSignatureMessage, except:
		// - 1 to MaxRequestAuthEntries for RequestAuthPartialSig
		// - up to 2 for a Proposer PostConsensusPartialSig at a Gloas slot
		limit := 1
		switch {
		case role == types.RoleProposerPreferences && partialSignatureMessages.Type == types.RequestAuthPartialSig:
			limit = MaxRequestAuthEntries
		case role == types.RoleProposer && partialSignatureMessages.Type == types.PostConsensusPartialSig && isGloas:
			limit = 2
		}
		if len(partialSignatureMessages.Messages) > limit {
			return ErrTooManyPartialSignatureMessages
		}
	}

	// Rule: every PartialSignatureMessage carries the same validator index
	for _, psigMsg := range partialSignatureMessages.Messages {
		if psigMsg.ValidatorIndex != partialSignatureMessages.Messages[0].ValidatorIndex {
			return ErrInconsistentValidatorIndex
		}
	}

	return nil
}

// ValidateGloasPartialSigDutyLogic holds this section's rules for ValidatePartialSigMessagesByDutyLogic, which calls it
// after ValidBeaconDuty.
func (mv *MessageValidation) ValidateGloasPartialSigDutyLogic(signedSSVMessage *types.SignedSSVMessage, partialSignatureMessages *types.PartialSignatureMessages) error {
	msgID := signedSSVMessage.SSVMessage.MsgID
	role := msgID.GetRoleType()
	slot := partialSignatureMessages.Slot

	// Rule: from the epoch after the fork, every validator registration is a replay
	if role == types.RoleValidatorRegistration && mv.CurrentEpoch() > mv.GloasForkEpoch() {
		return ErrValidatorRegistrationRetired
	}

	// Rule: the validator must be assigned to the duty, once the duties for the slot's epoch are known and fresh
	switch role {
	case types.RolePTCAttester:
		if mv.FreshDutiesKnown(types.BNRolePTCAttester, slot) && !mv.HasPTCDuty(msgID.GetSenderID(), slot) {
			return ErrNoDuty
		}
	case types.RoleProposerPreferences:
		if mv.FreshDutiesKnown(types.BNRoleProposer, slot) && !mv.HasProposerDuty(msgID.GetSenderID(), slot) {
			return ErrNoDuty
		}
	}

	// Rule: distinct signing-root budgets for the proposer-preferences types
	switch partialSignatureMessages.Type {
	case types.ProposerPreferencesPartialSig:
		return mv.ValidDistinctRootBudget(msgID, partialSignatureMessages, MaxProposerPreferencesDistinctRoots)
	case types.RequestAuthPartialSig:
		return mv.ValidDistinctRootBudget(msgID, partialSignatureMessages, MaxRequestAuthDistinctRoots)
	}

	return nil
}

// ValidDistinctRootBudget checks a packet against the signing roots recorded for (MsgID, signer, Slot, Type).
// Roots are recorded per signer, not per peer, and only when the message is accepted (see UpdateState).
func (mv *MessageValidation) ValidDistinctRootBudget(msgID types.MessageID, partialSignatureMessages *types.PartialSignatureMessages, budget int) error {
	signer := partialSignatureMessages.Messages[0].Signer
	recorded := mv.RecordedSigningRoots(msgID, signer, partialSignatureMessages.Slot, partialSignatureMessages.Type)

	newRoots := make(map[[32]byte]struct{})
	for _, psigMsg := range partialSignatureMessages.Messages {
		if !recorded.Contains(psigMsg.SigningRoot) {
			newRoots[psigMsg.SigningRoot] = struct{}{}
		}
	}

	if len(newRoots) == 0 {
		return ErrSigningRootNotNew
	}
	if recorded.Len()+len(newRoots) > budget {
		return ErrSigningRootBudgetExceeded
	}
	return nil
}
```


### Observations

- Proposal and round-change justifications were not included because they are too complex to implement at the message validation level. The cost of adding this complexity is not justified since the message count check already prevents any related attack.


### Rules suggestions for future
- Priority-based message handling: priority based on type and sender.
- Message aggregation: aggregate similar messages (e.g. wait for a quorum of prepares, commits, round-changes, partial-sig) before delivering to the app.