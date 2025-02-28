
## Termns
**C-value**: the amount of DNA contained within a haploid nucleus (e.g., a gamete) or one half the amount in a diploid somatic cell of a eukaryotic organism, expressed in picograms (1pg = 10−12 g).

## Numbers
- 10^13 different cells in the adult human
- 20,000 genes
- 5% DNA is conserved but only 1.5% encodes proteins
- Transposable elements make up almost half of the human genome
- G/C is 20% of human genome, A/T is 80% of human genome (Chargaff's Rules)

## Stats Basics
- know your sample space
  - Conditions: spatial, temporal, treatment – think about controlling for multiple variables
  - Think globally – interaction between local features and global features
  - Be comprehensive about what assumptions are made -- some we know, some we don’t
- signal to noise ratio
  - sensitivity: measures the proportion of positive test results out of all truly positive samples. (TP) / (TP + FN)
  - specificity: measures the proportion of negative test results out of all truly negative samples. (TN) / (TN + FP)
<img width="504" alt="Positve vs Negative Table" src="https://github.com/user-attachments/assets/c0609e91-4b21-4715-a68c-14242e36507c" />
  - what is the control?
- probability

<img width="801" alt="conditional probability" src="https://github.com/user-attachments/assets/9dc14688-5f19-4023-bbc4-4836e39e146f" />

<img width="797" alt="derivative of bayes' rule" src="https://github.com/user-attachments/assets/53b9c645-93b4-491c-9a53-999e8b1b9d75" />

- distributions: The mathematical function that gives the probabilities of occurrence of different possible outcomes for an experiment. It is a mathematical description of a random phenomenon in terms of its sample space and the probabilities of events (subsets of the sample space).
  - normal/gaussian

<img width="787" alt="normal (gaussian) distribution" src="https://github.com/user-attachments/assets/19b9ab4d-7d1b-4954-8ac8-f0accf24309e" />
  - Central Limit Theorem: Under appropriate conditions, the distribution of a normalized version of the sample mean converges to a standard normal distribution. This holds even if the original variables themselves are not normally distributed.

<img width="797" alt="central limit theorem" src="https://github.com/user-attachments/assets/f15be9d9-8f42-4408-9be9-46f8906ab06f" />

  - Poisson Distribution: A discrete probability distribution that expresses the probability of a given number of events occurring in a fixed interval of time or space if these events occur with a known constant mean rate and independently of the time since the last event. In Poisson distribution, variance and mean are equal.
<img width="805" alt="poison distribution" src="https://github.com/user-attachments/assets/b63d55c1-ba31-4402-b0f6-0eeba9a63942" />

Example: If we sequenced the genome to 10X coverage, what is the probability for a specific base to have been covered 5 times?
x = 5
lambda (mean) = 10

10^5e^(-10)/5! = 0.038 (3.8% of bases are covered 5 times)

Example: If we sequenced the genome to 10X coverage, what is the probability for a specific base to have been covered at least 5 times?

P(5,10)+P(6,10)+...+P(max,10) = 1-[P(0,10)+P(1,10)+P(2,10)+P(3,10)+P(4,10)] = 0.97 (97% bases)

Example: A standard DNA purification protocol results un fragements with an average size of 50 kbp. In other words, on average, the purified DNA has a double-stranded break every 50 kilobases. Using this information, what fraction of fragments will be 100kb or longer

100kb normally contained 2 breaks, so our lambda/mean - 2
## ASK ABOUT THIS ONE
P(100, 2) = 2^100e^(-2)/100! 

  - binomial: A discrete probability distribution to describe the number of successes in a sequence of n independent experiments. The binomial distribution is frequently used to model the number of successes in a sample of size n drawn with replacement from a population of size N. Probability mass function (a coin toss)

## ASK ABOUT THIS ONE
Example: A CpG site is 50% methylated. Using bisulfite sequencing, I collected 4 reads showing methylated CpG, and 3 reads showing unmethylated CpG. What’s the probability of seeing this?

P(4, 7, 0.5) = (7 take 4) 0.5^4 (1 - 0.5)^(7-4) = 0.273 

What is the p-value of seeing this?

Example: After alignment, a particular base is covered by 7 reads. If the accuracy of the platform is 85%, the errors are equally distributed among the 3 types of "wrong" bases, and you only make a base call if 4 or more of the reads agree, then what is the probability of call that base correctly and ot making a "no call" or an incorrect call?

The probability of getting a set number of correct calls in a number of trails follows the binomial distribution. We want the porbabilitt of making > or equal to 4 correct calls in 7 trials

  - negative binomial
  - multinomial
  - extreme
  - discrete vs continuous
  - Hypergeometric Distribution
<img width="799" alt="Hypergeometric Distribution" src="https://github.com/user-attachments/assets/b3182ee4-2177-4726-a94d-6cf802593932" />
<img width="778" alt="Hypergeometric Distribution Example" src="https://github.com/user-attachments/assets/2ec6d516-1fa6-4a34-a69b-850ecd8f6430" />


<img width="797" alt="examples of distributions" src="https://github.com/user-attachments/assets/8a695be0-18cb-4c21-8155-e43442da5adf" />

- the P value: the probability of obtaining test results at least as extreme as the results actually observed, under the assumption that the null hypothesis is correct.

<img width="721" alt="p-value" src="https://github.com/user-attachments/assets/64f5b7bc-7737-4ae2-8364-115d930351f9" />

- Bayes' rule

# Sequencing Technologies 

# Homology
**homologs**: genes/sequences sharing a common origin (two things either are or are not homologs)
**orthologs**: genes orginated from a single ancestral gene in the last common ancestor of the compared genomes; genes related via speciation (we assume that ortholog genes have similar function BUT that isn't always true)
**paralogs**: genes related via duplication

