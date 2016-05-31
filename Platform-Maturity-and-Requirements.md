**All of this document is only a proposal yet**

# Maturity
We distinguish the following levels of maturity in mbeddr Platform:

## Stable
 * Meets the Requirements below
 * Will be maintained
 * Will stay stable
 * Can be expected to "just work"

## Staging
 * Not yet as mature as Stable
 * Aims to get there
 * Won't stay in Staging forever -- either develops to be Stable or drops out

# Requirements

## Code quality
 * No log output
 * All dependencies met, no unnecessary dependencies
 * Only unavoidable (i. e. false positive) errors / warnings / infos in model check

## Tests
 * If all tests are green we need to be sure it works
 * Maybe exception for UI-heavy stuff (hard to test)

## Documentation

## Examples

## Organization
 * At least two people know and understand the implementation
