This work relies on a portion of the publicly available [Mind-Brain-Body dataset](https://fcon_1000.projects.nitrc.org/indi/retro/MPI_LEMON.html).

The portion of the data used in this work is described in detail in Mendes et al. ["A functional connectome phenotyping dataset including cognitive state and personality measures"](https://www.nature.com/articles/sdata2018307), Scientific Data 6 (2019].

This portion of the dataset was selected because, in this case, resting-state scans were accompanied by experiential information acquired via the short-New-York-Cognition Questionnaire (sNYCQ).

In this page we provide information so that others can select these reports appropriately.

## s-NYCQ: When was it administered?

The s-NYCQ was administered in 7 different occasions to almost all participants: 

* **Prior to entering the scanner**: 'pre-ses-02'

* **After each of the 4 resting-state scans**: 'post-ses-02-run-02-acq-AP', 'post-ses-02-run-02-acq-PA', 'post-ses-02-run-01-acq-AP', 'post-ses-02-run-01-acq-PA'

* **After a couple of computerized tasks**: ('post-ses-02-task-ETS','post-ses-02-task-CPTS').

Here we will use only the questionnaires administered following each resting state scan.

## s-NYCQ: Content/Structure

Description of the sNYCQ - as described in <a href='https://www.nature.com/articles/sdata2018307'>Mendes et al. (2019)</a>:

* sNYCQ is similar to NYC-Q, but only includes 12 questions (instead of 31).
* sNYCQ collects information about the form and content of mind-wandering (as it is the case with the original version of the NYC-Q).
* sNYCQ was administered digitally (while in the scanner) using a digital format of a scale bar:
    * Resolution = increments of 5%
    * 0% = "describes my thoughts not at all"
    * 100% = "describes my thoughts completely"

**<u>NOTE</u>**: Although <a href='https://www.nature.com/articles/sdata2018307'>Mendes et al. (2019)</a> mentions that this shorter version of the NYC-Q was previously used by <a href='https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0077554'>Ruby et al. (2013)</a>, that is not exactly correct. Ruby et al. only used 9 questions (not 12 as in here), and their questions were about content and mood, which is an additional difference.

## MPI-Dataset: Subject / Scan counts that enter our analyses

* MPI Mind-Brain-Body Dataset total number of subjects: 318 <sup>1</sup>
* LEMON Portion (ses-01): number of subjects: 228 subjects
* N&C   Portion (ses-02): number of subjects: 199 subjects <sup>2</sup>
    * 194 subjects with 4 runs: (Not listed)
    * 3   subjects with 3 runs: 010029, 010083, 010133
    * 1   subjects with 2 runs: 010087
    * 1   subjects with 1 runs: 010180
    * 5   subjects with 0 scans: 010020, 010032, 010061, 010079 and 010081 (see note 2 below)

**<u>NOTE 1</u>**: There is overlap between the two samples. That is why the total is not 228 + 199 = 427

**<u>NOTE 2</u>**: Despite SNYCQ answers being available in the SNYCQ table for subjects 010020, 010032, 010061, 010079 and 010081; there is not fMRI data for session 02 for these subjects. The fact that SNYCQ answers exists suggest those scans were acquired (as the SNYCQ contains responses about the thoughts during the scans); yet the associated fMRI scans are nowhere to be found. 

In summary, the data considered in this work is:

* fMRI data for (194 sbjs * 4 scans/sbjs) + (3 sbjs * 3 scans/sbjs) + (1 sbj * 2 scans/sbj) + (1 sbj * 1scan/sbj) = 788 resting-state scans
* <u>But not all scans have a completed sNYCQ. The questionnaire was only recorded following only 693 runs (out of the 788 available) </u> (see <a href='https://www.nature.com/articles/sdata2018307/tables/3'>Table 2 in Mendes et al. 2019</a>). Those are the ones being considered in this work.
