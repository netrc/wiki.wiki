
const accounts = {
  mainBrokerage: 200000,
  main401k: 200000
}

const annuity62 = 2000
const annuity67 = 3000
const annuity70 = 3800

const accInt = 0.05
const costInf = 0.025

let monthlyCosts = 5000

const accIntMonthly = 1.0 + accInt/12.0
const costInfMonthly = 1.0 + costInf/12.0

const miscTaxRate = 1.0 - .15


// Create our number formatter.
var formatter = new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',

  // These options are needed to round to whole numbers if that's what you want.
  //minimumFractionDigits: 0, // (this suffices for whole numbers, but will print 2500.10 as $2,500.1)
  //maximumFractionDigits: 0, // (causes 2500.99 to be printed as $2,501)
})

//formatter.format(2500); /* $2,500.00 */
//const MR = f => Math.round(f)
const MR = f => formatter.format(f)

const mPrintOut = (m,y,acc) => {
  console.log(`${y}-${m} (${MR(monthlyCosts)})  ${MR(acc.mainBrokerage)} ${MR(acc.main401k)}`)
}

const yPrintOut = (y,acc) => {
  console.log(`${y}---- ${MR(acc.mainBrokerage)} ${MR(acc.main401k)}`)
}

const scenA1_ann = (y,m) => {
  let total_ann = 0
  if (y>=62) { // ss
    total_ann += annuity62
  }
  return total_ann
}


const scenA1_m = (y,m) => {   // from 59 to 62
  const mc = monthlyCosts - scenA1_ann(y,m)
  if (accounts.mainBrokerage > mc) {
    accounts.mainBrokerage -= mc
  } else {
    accounts.main401k -= mc
  }
  monthlyCosts *= costInfMonthly

  accounts.mainBrokerage *= accIntMonthly
  accounts.main401k *= accIntMonthly
}
const scenA1_y = y => {   // from 59 to 62
  accounts.mainBrokerage *= miscTaxRate
}

[59,60,61,62,63].forEach( y => {
  [1,2,3,4,5,6,7,8,9,10,11,12].forEach( m => {
    scenA1_m(y,m)
    mPrintOut(m,y,accounts)
  })
  scenA1_y(y)
  yPrintOut(y,accounts)
})

