### References

[MARC Code List for Relators](https://www.loc.gov/marc/relators/relaterm.html)

[Workbench Documentation](https://mjordan.github.io/islandora_workbench_docs/fields/#typed-relation-fields)

## Linked Agents

Linked agents are the individuals or organizations that are connected to materials in the collections. Note: In some documentation, this field is referred to as "Typed Relation."

An item can have multiple Linked Agents, separated by the pipe character "|"

Three letter role codes from the relators taxonomy define the relationship between materials and linked agents. 

The linked agent will also need to be defined as either a `person` or `corporate_body`.


The prefix for `field_linked_agent` is structured as `relators:[role]:[person/corporate_body]:[Name]`.

> **Example:** _A video was produced by the organization AS220 and the individual Richard Goulis, and distributed by Cox Communications._
> 
> _The value for field_linked_agent is:_
>
> _`relators:pro:corporate_body:AS220|relators:dst:corporate_body:Cox Communications|relators:pro:person:Goulis, Richard`_

**Commonly used roles are in bold.**

Role | Prefix
----|----
Abridger |	relators:abr
Actor |	relators:act
Adapter |	relators:adp
Addressee |	relators:rcp
Analyst |	relators:anl
Animator |	relators:anm
Annotator |	relators:ann
Appellant |	relators:apl
Appellee |	relators:ape
Applicant |	relators:app
Architect |	relators:arc
Arranger |	relators:arr
Art copyist |	relators:acp
Art director |	relators:adi
**Artist** |	**relators:art**
Artistic director |	relators:ard
Assignee |	relators:asg
Associated name |	relators:asn
Attributed name |	relators:att
Auctioneer |	relators:auc
**Author** |	**relators:aut**
Author in quotations or text abstracts |	relators:aqt
Author of afterword, colophon, etc. |	relators:aft
Author of dialog |	relators:aud
Author of introduction, etc. |	relators:aui
Autographer |	relators:ato
Bibliographic antecedent |	relators:ant
Binder |	relators:bnd
Binding designer |	relators:bdd
Blurb writer |	relators:blw
Book designer |	relators:bkd
Book producer |	relators:bkp
Bookjacket designer |	relators:bjd
Bookplate designer |	relators:bpd
Bookseller |	relators:bsl
Braille embosser |	relators:brl
Broadcaster |	relators:brd
Calligrapher |	relators:cll
Cartographer |	relators:ctg
Caster |	relators:cas
Censor |	relators:cns
Choreographer |	relators:chr
Cinematographer |	relators:cng
Client |	relators:cli
Collaborator (Depricated; use Contributor (relators:ctb)) |	relators:clb
Collection registrar |	relators:cor
Collector |	relators:col
Collotyper |	relators:clt
Colorist |	relators:clr
Commentator |	relators:cmm
Commentator for written text |	relators:cwt
Compiler |	relators:com
Complainant |	relators:cpl
Complainant-appellant |	relators:cpt
Complainant-appellee |	relators:cpe
Composer |	relators:cmp
Compositor |	relators:cmt
Conceptor |	relators:ccp
Conductor |	relators:cnd
Conservator |	relators:con
Consultant |	relators:csl
Consultant to a project |	relators:csp
Contestant |	relators:cos
Contestant-appellant |	relators:cot
Contestant-appellee |	relators:coe
Contestee |	relators:cts
Contestee-appellant |	relators:ctt
Contestee-appellee |	relators:cte
Contractor |	relators:ctr
**Contributor** |	**relators:ctb**
Copyright claimant |	relators:cpc
Copyright holder |	relators:cph
Corrector |	relators:crr
**Correspondent** |	**relators:crp**
Costume designer |	relators:cst
Court governed |	relators:cou
Court reporter |	relators:crt
Cover designer |	relators:cov
**Creator** |	**relators:cre**
**Curator** |	**relators:cur**
Dancer |	relators:dnc
Data contributor |	relators:dtc
Data manager |	relators:dtm
Dedicatee |	relators:dte
Dedicator |	relators:dto
Defendant |	relators:dfd
Defendant-appellant |	relators:dft
Defendant-appellee |	relators:dfe
Degree granting institution |	relators:dgg
Degree supervisor |	relators:dgs
Delineator |	relators:dln
Depicted |	relators:dpc
Depositor |	relators:dpt
Designer |	relators:dsr
Director |	relators:drt
Dissertant |	relators:dis
Distribution place |	relators:dbp
Distributor |	relators:dst
**Donor** |	**relators:dnr**
Draftsman |	relators:drm
Dubious author |	relators:dub
**Editor** |	**relators:edt**
Editor of compilation |	relators:edc
Editor of moving image work |	relators:edm
Electrician |	relators:elg
Electrotyper |	relators:elt
Enacting jurisdiction |	relators:enj
Engineer |	relators:eng
Engraver |	relators:egr
Etcher |	relators:etr
Event place |	relators:evp
Expert |	relators:exp
Facsimilist |	relators:fac
Field director |	relators:fld
Film director |	relators:fmd
Film distributor |	relators:fds
Film editor |	relators:flm
Film producer |	relators:fmp
**Filmmaker** |	**relators:fmk**
First party |	relators:fpy
Forger |	relators:frg
Former owner |	relators:fmo
**Funder** |	**relators:fnd**
Geographic information specialist |	relators:gis
Graphic technician |	relators:grt
Honoree |	relators:hnr
Host |	relators:hst
Host institution |	relators:his
Illuminator |	relators:ilu
**Illustrator** |	**relators:ill**
Inscriber |	relators:ins
Instrumentalist |	relators:itr
**Interviewee** |	**relators:ive**
**Interviewer** |	**relators:ivr**
Inventor |	relators:inv
Issuing body |	relators:isb
Judge |	relators:jud
Jurisdiction governed |	relators:jug
Laboratory |	relators:lbr
Laboratory director |	relators:ldr
Landscape architect |	relators:lsa
Lead |	relators:led
Lender |	relators:len
Libelant |	relators:lil
Libelant-appellant |	relators:lit
Libelant-appellee |	relators:lie
Libelee |	relators:lel
Libelee-appellant |	relators:let
Libelee-appellee |	relators:lee
Librettist |	relators:lbt
Licensee |	relators:lse
Licensor |	relators:lso
Lighting designer |	relators:lgd
Lithographer |	relators:ltg
Lyricist |	relators:lyr
Manufacture place |	relators:mfp
Manufacturer |	relators:mfr
Marbler |	relators:mrb
Markup editor |	relators:mrk
Medium |	relators:med
Metadata contact |	relators:mdc
Metal-engraver |	relators:mte
Minute taker |	relators:mtk
Moderator |	relators:mod
Monitor |	relators:mon
Music copyist |	relators:mcp
Musical director |	relators:msd
Musician |	relators:mus
Narrator |	relators:nrt
Onscreen presenter |	relators:osp
Opponent |	relators:opn
Organizer |	relators:orm
Originator |	relators:org
Other |	relators:oth
Owner |	relators:own
Panelist |	relators:pan
Papermaker |	relators:ppm
Patent applicant |	relators:pta
Patent holder |	relators:pth
Patron |	relators:pat
Performer |	relators:prf
Permitting agency |	relators:pma
Photographer |	relators:pht
Plaintiff |	relators:ptf
Plaintiff-appellant |	relators:ptt
Plaintiff-appellee |	relators:pte
Platemaker |	relators:plt
Praeses |	relators:pra
Presenter |	relators:pre
Printer |	relators:prt
Printer of plates |	relators:pop
Printmaker |	relators:prm
Process contact |	relators:prc
Producer |	relators:pro
Production company |	relators:prn
Production designer |	relators:prs
Production manager |	relators:pmn
Production personnel |	relators:prd
Production place |	relators:prp
Programmer |	relators:prg
Project director |	relators:pdr
Proofreader |	relators:pfr
Provider |	relators:prv
Publication place |	relators:pup
**Publisher** |	**relators:pbl**
Publishing director |	relators:pbd
Puppeteer |	relators:ppt
Radio director |	relators:rdd
Radio producer |	relators:rpc
Recording engineer |	relators:rce
Recordist |	relators:rcd
Redactor |	relators:red
Renderer |	relators:ren
Reporter |	relators:rpt
Repository |	relators:rps
Research team head |	relators:rth
Research team member |	relators:rtm
Researcher |	relators:res
Respondent |	relators:rsp
Respondent-appellant |	relators:rst
Respondent-appellee |	relators:rse
Responsible party |	relators:rpy
Restager |	relators:rsg
Restorationist |	relators:rsr
Reviewer |	relators:rev
Rubricator |	relators:rbr
Scenarist |	relators:sce
Scientific advisor |	relators:sad
Screenwriter |	relators:aus
Scribe |	relators:scr
Sculptor |	relators:scl
Second party |	relators:spy
Secretary |	relators:sec
Seller |	relators:sll
Set designer |	relators:std
Setting |	relators:stg
Signer |	relators:sgn
Singer |	relators:sng
Sound designer |	relators:sds
Speaker |	relators:spk
Sponsor |	relators:spn
Stage director |	relators:sgd
Stage manager |	relators:stm
Standards body |	relators:stn
Stereotyper |	relators:str
Storyteller |	relators:stl
Supporting host |	relators:sht
Surveyor |	relators:srv
Teacher |	relators:tch
Technical director |	relators:tcd
Television director |	relators:tld
Television producer |	relators:tlp
Thesis advisor |	relators:ths
Transcriber |	relators:trc
Translator |	relators:trl
Type designer |	relators:tyd
Typographer |	relators:tyg
University place |	relators:uvp
Videographer |	relators:vdg
Vocalist (Depricated; use Singerrelators:sng) |	relators:voc
Voice actor |	relators:vac
Witness |	relators:wit
Wood engraver |	relators:wde
Woodcutter |	relators:wdc
Writer of accompanying material |	relators:wam
Writer of added commentary |	relators:wac
Writer of added lyrics |	relators:wal
Writer of added text |	relators:wat
Writer of introduction |	relators:win
Writer of preface |	relators:wpr
Writer of supplementary textual content |	relators:wst